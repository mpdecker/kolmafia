# KoLmafia Mobile Phase 4 — Social & Economy Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Port KoLmafia's chat, shop/coinmaster/mall, and buff-sending subsystems to the `kolmafia-mobile` KMP shared module, producing full social and economic feature parity with the desktop app.

**Architecture:** All game logic lives in `shared/src/commonMain` as pure Kotlin. The HTTP layer (Ktor + `KOL_BASE_URL`), DI (Koin), and `Preferences` are already wired from Phases 1–3. No SQLDelight — the project uses in-memory StateFlow state. Compose Multiplatform UI lives in `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/`. New screens are added as tabs to `App.kt`.

**Tech Stack:** Kotlin Multiplatform, Ktor client + MockEngine, kotlinx.serialization, kotlinx.coroutines, Koin, Compose Multiplatform, kotlin.test

**Repo:** `C:\Development\kolmafia-mobile` — all paths are relative to this root.

**Package root:** `net.sourceforge.kolmafia`

**Assumes:** Phases 1–3 in place — `HttpClient` (injectable via Koin), `KOL_BASE_URL`, `KoLCharacter`, `Preferences`, `GameEventBus`, `InventoryManager`, `SessionManager`, `SkillManager`, and 5-tab `App.kt` navigation already exist.

**Key patterns to follow (from existing code):**
- Requests: `client.submitForm("$KOL_BASE_URL/page.php", parameters { ... })` or `client.get("$KOL_BASE_URL/api.php") { parameter(...) }`
- Koin: `singleOf(::ClassName)` where constructor params are all injectable; `single { ... }` for manual wiring
- Screens: `@Composable fun FooScreen()` with `koinInject()` inside; added as new `when(selectedTab)` branch in `App.kt`
- Tests: `MockEngine { request -> when { ... respond(...) } }` + `HttpClient(engine) { install(ContentNegotiation) { json(...) } }` + `runTest { }`
- State: `MutableStateFlow<State>` exposed as `StateFlow` via `.asStateFlow()`

---

## File Map

```
shared/src/commonMain/kotlin/net/sourceforge/kolmafia/
  chat/
    ChatMessage.kt          — immutable message data model + ChatPollResponse
    ChatParser.kt           — JSON → ChatPollResponse (kotlinx.serialization)
    ChatPoller.kt           — coroutine polling loop (replaces desktop ChatPoller Thread)
    ChatSender.kt           — outgoing message submission (public + PM)
    ChatManager.kt          — routes messages to per-channel StateFlow<List<ChatMessage>>
  shop/
    ItemStack.kt            — itemId + count + isMeat (used for shop costs)
    ShopRow.kt              — rowId + item + costs list
    CoinmasterData.kt       — coinmaster metadata (name, token, shopId, buy/sell items)
    CoinmasterRegistry.kt   — lazily-initialized registry of well-known coinmasters
    ShopRequest.kt          — Ktor POST to shop.php for plain shop purchases
    CoinmasterRequest.kt    — Ktor POST to shop.php for coinmaster buy/sell
  mall/
    MallListing.kt          — one store's listing (shopId, price, quantity)
    MallSearchRequest.kt    — Ktor POST search against mall.php
    MallPurchaseRequest.kt  — Ktor POST single-store purchase
    MallPriceManager.kt     — in-memory price cache with injectable Clock interface
  buffbot/
    BuffCost.kt             — buffId + buffName + meatCost + turns
    BuffBotDatabase.kt      — in-memory price table of well-known buffs
    BuffBotManager.kt       — validate + send buff request PM via ChatSender

  ui/
    chat/
      ChatScreen.kt         — channel list + message list + send input
    shop/
      ShopScreen.kt         — coinmaster list + buy-item grid
    mall/
      MallScreen.kt         — search bar + listing cards + buy button

shared/src/commonTest/kotlin/net/sourceforge/kolmafia/
  chat/
    ChatParserTest.kt
    ChatPollerTest.kt
    ChatSenderTest.kt
    ChatManagerTest.kt
  shop/
    CoinmasterRegistryTest.kt
    ShopRequestTest.kt
    CoinmasterRequestTest.kt
  mall/
    MallSearchRequestTest.kt
    MallPurchaseRequestTest.kt
    MallPriceManagerTest.kt
  buffbot/
    BuffBotManagerTest.kt

Modify:
  shared/src/commonMain/kotlin/net/sourceforge/kolmafia/di/SharedModule.kt
  shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/App.kt
```

---

## Task 1: ChatMessage Model and JSON Parser

**Files:**
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatMessage.kt`
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatParser.kt`
- Create: `shared/src/commonTest/kotlin/net/sourceforge/kolmafia/chat/ChatParserTest.kt`

### KoL server contract
`GET $KOL_BASE_URL/newchatmessages.php?lasttime=<seq>` returns:
```json
{
  "msgs": [
    { "type": "public", "who": {"id":"123","name":"Tester"}, "channel": "clan",
      "msg": "hello", "time": "1717300000" },
    { "type": "private", "who": {"id":"456","name":"Other"}, "channel": "",
      "msg": "hey", "time": "1717300001" }
  ],
  "last": "1717300001",
  "delay": 3000
}
```

- [ ] **Step 1: Write the failing test**

```kotlin
// shared/src/commonTest/kotlin/net/sourceforge/kolmafia/chat/ChatParserTest.kt
package net.sourceforge.kolmafia.chat

import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertNull
import kotlin.test.assertTrue

class ChatParserTest {

    private val sampleJson = """
        {
          "msgs": [
            { "type": "public", "who": {"id":"123","name":"Tester"},
              "channel": "clan", "msg": "hello", "time": "1717300000" },
            { "type": "private", "who": {"id":"456","name":"Other"},
              "channel": "", "msg": "hey", "time": "1717300001" }
          ],
          "last": "1717300001",
          "delay": 3000
        }
    """.trimIndent()

    @Test
    fun parse_returnsCorrectMessageCount() {
        val result = ChatParser.parse(sampleJson)
        assertEquals(2, result.messages.size)
    }

    @Test
    fun parse_publicMessage_setsChannel() {
        val result = ChatParser.parse(sampleJson)
        val msg = result.messages[0]
        assertEquals("clan", msg.channel)
        assertEquals("Tester", msg.sender)
        assertEquals("hello", msg.content)
        assertNull(msg.recipient)
    }

    @Test
    fun parse_privateMessage_nullChannel() {
        val result = ChatParser.parse(sampleJson)
        val msg = result.messages[1]
        assertNull(msg.channel)
        assertEquals("Other", msg.sender)
    }

    @Test
    fun parse_setsLastTimeAndDelay() {
        val result = ChatParser.parse(sampleJson)
        assertEquals("1717300001", result.lastTime)
        assertEquals(3000L, result.delayMillis)
    }

    @Test
    fun parse_emptyMsgs_returnsEmpty() {
        val json = """{"msgs":[],"last":"0","delay":3000}"""
        val result = ChatParser.parse(json)
        assertTrue(result.messages.isEmpty())
        assertEquals("0", result.lastTime)
    }

    @Test
    fun parse_slashMeMsg_isAction() {
        val json = """
            {"msgs":[{"type":"public","who":{"id":"1","name":"A"},
            "channel":"clan","msg":"/me waves","time":"1"}],"last":"1","delay":3000}
        """.trimIndent()
        val result = ChatParser.parse(json)
        assertTrue(result.messages[0].isAction)
    }

    @Test
    fun parse_systemMsg_skipped() {
        val json = """
            {"msgs":[{"type":"system","msg":"[chat connected]","time":"1"}],
             "last":"1","delay":3000}
        """.trimIndent()
        val result = ChatParser.parse(json)
        assertTrue(result.messages.isEmpty())
    }
}
```

- [ ] **Step 2: Run test to confirm it fails**

```
cd C:\Development\kolmafia-mobile
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.chat.ChatParserTest" --info
```
Expected: FAIL — `ChatParser`, `ChatMessage`, `ChatPollResponse` not defined.

- [ ] **Step 3: Implement ChatMessage**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatMessage.kt
package net.sourceforge.kolmafia.chat

data class ChatMessage(
    val sender: String,
    val senderId: String,
    val recipient: String?,
    val channel: String?,       // null for private messages
    val content: String,
    val isAction: Boolean,
    val epochSeconds: Long
)

data class ChatPollResponse(
    val messages: List<ChatMessage>,
    val lastTime: String,
    val delayMillis: Long
)
```

- [ ] **Step 4: Implement ChatParser**

`kotlinx-serialization-json` is already in the project dependencies.

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatParser.kt
package net.sourceforge.kolmafia.chat

import kotlinx.serialization.json.*

object ChatParser {

    fun parse(json: String): ChatPollResponse {
        val root = Json.parseToJsonElement(json).jsonObject
        val lastTime = root["last"]?.jsonPrimitive?.content ?: "0"
        val delay = root["delay"]?.jsonPrimitive?.long ?: 3000L
        val msgs = root["msgs"]?.jsonArray ?: JsonArray(emptyList())

        val messages = msgs.mapNotNull { element ->
            val obj = element.jsonObject
            val type = obj["type"]?.jsonPrimitive?.content ?: return@mapNotNull null
            if (type == "system") return@mapNotNull null

            val who = obj["who"]?.jsonObject
            val sender = who?.get("name")?.jsonPrimitive?.content ?: "Unknown"
            val senderId = who?.get("id")?.jsonPrimitive?.content ?: "0"
            val channel = obj["channel"]?.jsonPrimitive?.content?.takeIf { it.isNotEmpty() }
            val content = obj["msg"]?.jsonPrimitive?.content ?: ""
            val time = obj["time"]?.jsonPrimitive?.long ?: 0L

            ChatMessage(
                sender = sender,
                senderId = senderId,
                recipient = if (type == "private") sender else null,
                channel = channel,
                content = content,
                isAction = content.startsWith("/me"),
                epochSeconds = time
            )
        }

        return ChatPollResponse(messages = messages, lastTime = lastTime, delayMillis = delay)
    }
}
```

- [ ] **Step 5: Run tests to confirm pass**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.chat.ChatParserTest" --info
```
Expected: 7 tests PASS.

- [ ] **Step 6: Commit**

```bash
git add shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatMessage.kt \
        shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatParser.kt \
        shared/src/commonTest/kotlin/net/sourceforge/kolmafia/chat/ChatParserTest.kt
git commit -m "feat(chat): ChatMessage model and JSON parser"
```

---

## Task 2: ChatPoller — Coroutine Polling Loop

**Files:**
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatPoller.kt`
- Create: `shared/src/commonTest/kotlin/net/sourceforge/kolmafia/chat/ChatPollerTest.kt`

The desktop `ChatPoller extends Thread` polls `newchatmessages.php?lasttime=<seq>` every 3 seconds. Here we use `delay()` in a coroutine. The `start()` / `stop()` API matches the pattern of `AdventureManager`.

- [ ] **Step 1: Write the failing test**

```kotlin
// shared/src/commonTest/kotlin/net/sourceforge/kolmafia/chat/ChatPollerTest.kt
package net.sourceforge.kolmafia.chat

import io.ktor.client.*
import io.ktor.client.engine.mock.*
import io.ktor.http.*
import kotlinx.coroutines.test.runTest
import kotlin.test.*

class ChatPollerTest {

    private fun mockClient(responseJson: String): HttpClient {
        val engine = MockEngine { _ ->
            respond(responseJson, HttpStatusCode.OK,
                headersOf(HttpHeaders.ContentType, "application/json"))
        }
        return HttpClient(engine)
    }

    @Test
    fun pollOnce_fetchesMessagesAndUpdatesLastTime() = runTest {
        val json = """{"msgs":[
            {"type":"public","who":{"id":"1","name":"A"},
             "channel":"clan","msg":"hi","time":"1000"}
        ],"last":"1000","delay":3000}"""
        val poller = ChatPoller(httpClient = mockClient(json), scope = this)
        val received = mutableListOf<ChatMessage>()
        poller.onMessages { received.addAll(it) }

        poller.pollOnce()

        assertEquals(1, received.size)
        assertEquals("A", received[0].sender)
        assertEquals("1000", poller.lastTime)
    }

    @Test
    fun pollOnce_emptyMessages_noCallback() = runTest {
        val json = """{"msgs":[],"last":"500","delay":3000}"""
        val poller = ChatPoller(httpClient = mockClient(json), scope = this)
        val received = mutableListOf<ChatMessage>()
        poller.onMessages { received.addAll(it) }

        poller.pollOnce()

        assertTrue(received.isEmpty())
        assertEquals("500", poller.lastTime)
    }

    @Test
    fun pollOnce_networkError_doesNotCrash() = runTest {
        val engine = MockEngine { throw Exception("network error") }
        val poller = ChatPoller(httpClient = HttpClient(engine), scope = this)

        // Should swallow the exception gracefully
        poller.pollOnce()
        assertEquals("0", poller.lastTime)
    }
}
```

- [ ] **Step 2: Run test to confirm fails**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.chat.ChatPollerTest" --info
```
Expected: FAIL.

- [ ] **Step 3: Implement ChatPoller**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatPoller.kt
package net.sourceforge.kolmafia.chat

import io.ktor.client.*
import io.ktor.client.request.*
import io.ktor.client.statement.*
import kotlinx.coroutines.*
import net.sourceforge.kolmafia.http.KOL_BASE_URL

class ChatPoller(
    private val httpClient: HttpClient,
    private val scope: CoroutineScope
) {
    var lastTime: String = "0"
        private set

    private val listeners = mutableListOf<(List<ChatMessage>) -> Unit>()
    private var pollingJob: Job? = null

    fun onMessages(listener: (List<ChatMessage>) -> Unit) {
        listeners += listener
    }

    suspend fun pollOnce() {
        try {
            val body = httpClient
                .get("$KOL_BASE_URL/newchatmessages.php") { parameter("lasttime", lastTime) }
                .bodyAsText()
            val response = ChatParser.parse(body)
            lastTime = response.lastTime
            if (response.messages.isNotEmpty()) {
                listeners.forEach { it(response.messages) }
            }
        } catch (_: Exception) {
            // Network errors are non-fatal; next poll will retry
        }
    }

    fun start() {
        pollingJob = scope.launch {
            while (isActive) {
                val body = runCatching {
                    httpClient.get("$KOL_BASE_URL/newchatmessages.php") {
                        parameter("lasttime", lastTime)
                    }.bodyAsText()
                }.getOrNull()
                if (body != null) {
                    val response = ChatParser.parse(body)
                    lastTime = response.lastTime
                    if (response.messages.isNotEmpty()) {
                        listeners.forEach { it(response.messages) }
                    }
                    delay(response.delayMillis)
                } else {
                    delay(3_000L)
                }
            }
        }
    }

    fun stop() {
        pollingJob?.cancel()
        pollingJob = null
    }
}
```

- [ ] **Step 4: Run tests to confirm pass**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.chat.ChatPollerTest" --info
```
Expected: 3 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatPoller.kt \
        shared/src/commonTest/kotlin/net/sourceforge/kolmafia/chat/ChatPollerTest.kt
git commit -m "feat(chat): coroutine-based ChatPoller"
```

---

## Task 3: ChatSender — Outgoing Messages

**Files:**
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatSender.kt`
- Create: `shared/src/commonTest/kotlin/net/sourceforge/kolmafia/chat/ChatSenderTest.kt`

Desktop: POST to `submitnewchat.php` with form fields `graf` (message) and `j=1` (JSON mode). Channel messages use `/channel message` prefix. PMs use `/msg recipient message`.

- [ ] **Step 1: Write the failing test**

```kotlin
// shared/src/commonTest/kotlin/net/sourceforge/kolmafia/chat/ChatSenderTest.kt
package net.sourceforge.kolmafia.chat

import io.ktor.client.*
import io.ktor.client.engine.mock.*
import io.ktor.http.*
import kotlinx.coroutines.test.runTest
import kotlin.test.*

class ChatSenderTest {

    private fun mockClientCapturing(): Pair<HttpClient, MutableList<String>> {
        val bodies = mutableListOf<String>()
        val engine = MockEngine { request ->
            bodies += request.body.toByteArray().decodeToString()
            respond("""{"msgs":[],"last":"0","delay":3000}""", HttpStatusCode.OK,
                headersOf(HttpHeaders.ContentType, "application/json"))
        }
        return HttpClient(engine) to bodies
    }

    @Test
    fun send_publicMessage_postsCorrectGraf() = runTest {
        val (client, bodies) = mockClientCapturing()
        val sender = ChatSender(httpClient = client)

        sender.send(channel = "clan", message = "hello world")

        assertEquals(1, bodies.size)
        val body = bodies[0]
        // URL-encoded: /clan hello world → %2Fclan+hello+world
        assertTrue(body.contains("graf=") && body.contains("clan"), "body: $body")
        assertTrue(body.contains("j=1"), "body: $body")
    }

    @Test
    fun send_privateMessage_usesSlashMsg() = runTest {
        val (client, bodies) = mockClientCapturing()
        val sender = ChatSender(httpClient = client)

        sender.sendPrivate(recipient = "Bob", message = "hey")

        val body = bodies[0]
        assertTrue(body.contains("msg") && body.contains("Bob"), "body: $body")
    }

    @Test
    fun send_returnsSuccess() = runTest {
        val (client, _) = mockClientCapturing()
        val sender = ChatSender(httpClient = client)

        val result = sender.send(channel = "trade", message = "selling stuff")

        assertTrue(result.isSuccess)
    }
}
```

- [ ] **Step 2: Run test to confirm fails**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.chat.ChatSenderTest" --info
```
Expected: FAIL.

- [ ] **Step 3: Implement ChatSender**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatSender.kt
package net.sourceforge.kolmafia.chat

import io.ktor.client.*
import io.ktor.client.request.forms.*
import io.ktor.http.*
import net.sourceforge.kolmafia.http.KOL_BASE_URL

class ChatSender(private val httpClient: HttpClient) {

    suspend fun send(channel: String, message: String): Result<Unit> = runCatching {
        httpClient.submitForm(
            url = "$KOL_BASE_URL/submitnewchat.php",
            formParameters = parameters {
                append("graf", "/$channel $message")
                append("j", "1")
            }
        )
        Unit
    }

    suspend fun sendPrivate(recipient: String, message: String): Result<Unit> = runCatching {
        httpClient.submitForm(
            url = "$KOL_BASE_URL/submitnewchat.php",
            formParameters = parameters {
                append("graf", "/msg $recipient $message")
                append("j", "1")
            }
        )
        Unit
    }
}
```

- [ ] **Step 4: Run tests to confirm pass**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.chat.ChatSenderTest" --info
```
Expected: 3 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatSender.kt \
        shared/src/commonTest/kotlin/net/sourceforge/kolmafia/chat/ChatSenderTest.kt
git commit -m "feat(chat): ChatSender for outgoing messages"
```

---

## Task 4: ChatManager — Dispatch and Channel State

**Files:**
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatManager.kt`
- Create: `shared/src/commonTest/kotlin/net/sourceforge/kolmafia/chat/ChatManagerTest.kt`

`ChatManager` receives `List<ChatMessage>` from `ChatPoller` and routes them to per-channel `StateFlow<List<ChatMessage>>`. The UI observes these flows. No persistence — in-memory only, consistent with the rest of the project.

- [ ] **Step 1: Write the failing test**

```kotlin
// shared/src/commonTest/kotlin/net/sourceforge/kolmafia/chat/ChatManagerTest.kt
package net.sourceforge.kolmafia.chat

import kotlinx.coroutines.flow.first
import kotlinx.coroutines.test.runTest
import kotlin.test.*

class ChatManagerTest {

    private fun msg(
        sender: String = "A", channel: String? = "clan",
        recipient: String? = null, content: String = "hi"
    ) = ChatMessage(sender = sender, senderId = "1", recipient = recipient,
        channel = channel, content = content, isAction = false, epochSeconds = 1L)

    @Test
    fun dispatch_publicMessage_appearsInChannelFlow() = runTest {
        val manager = ChatManager()
        manager.dispatch(listOf(msg(sender = "Alice", channel = "clan", content = "hi")))

        val messages = manager.channelFlow("clan").first()
        assertEquals(1, messages.size)
        assertEquals("Alice", messages[0].sender)
    }

    @Test
    fun dispatch_privateMessage_appearsInPmFlow() = runTest {
        val manager = ChatManager()
        manager.dispatch(listOf(msg(sender = "Bob", channel = null, recipient = "Bob")))

        val messages = manager.pmFlow("Bob").first()
        assertEquals(1, messages.size)
        assertEquals("Bob", messages[0].sender)
    }

    @Test
    fun dispatch_updatesKnownChannels() = runTest {
        val manager = ChatManager()
        manager.dispatch(listOf(msg(channel = "trade")))

        assertTrue("trade" in manager.knownChannels.value)
    }

    @Test
    fun dispatch_multipleMessages_preservesOrder() = runTest {
        val manager = ChatManager()
        val msgs = (1..3).map { i ->
            msg(sender = "S$i", channel = "clan", content = "msg$i")
        }

        manager.dispatch(msgs)

        val stored = manager.channelFlow("clan").first()
        assertEquals(listOf("msg1", "msg2", "msg3"), stored.map { it.content })
    }

    @Test
    fun channelFlow_multipleChannels_isolated() = runTest {
        val manager = ChatManager()
        manager.dispatch(listOf(msg(channel = "clan", content = "in clan")))
        manager.dispatch(listOf(msg(channel = "trade", content = "in trade")))

        assertEquals(1, manager.channelFlow("clan").first().size)
        assertEquals("in clan", manager.channelFlow("clan").first()[0].content)
        assertEquals(1, manager.channelFlow("trade").first().size)
    }
}
```

- [ ] **Step 2: Run test to confirm fails**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.chat.ChatManagerTest" --info
```
Expected: FAIL.

- [ ] **Step 3: Implement ChatManager**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatManager.kt
package net.sourceforge.kolmafia.chat

import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow

class ChatManager {
    private val channelBuffers = mutableMapOf<String, MutableStateFlow<List<ChatMessage>>>()
    private val pmBuffers = mutableMapOf<String, MutableStateFlow<List<ChatMessage>>>()

    private val _knownChannels = MutableStateFlow<Set<String>>(emptySet())
    val knownChannels: StateFlow<Set<String>> = _knownChannels.asStateFlow()

    fun channelFlow(channel: String): StateFlow<List<ChatMessage>> =
        channelBuffers.getOrPut(channel) { MutableStateFlow(emptyList()) }.asStateFlow()

    fun pmFlow(sender: String): StateFlow<List<ChatMessage>> =
        pmBuffers.getOrPut(sender) { MutableStateFlow(emptyList()) }.asStateFlow()

    fun dispatch(messages: List<ChatMessage>) {
        for (msg in messages) {
            when {
                msg.channel != null -> {
                    val flow = channelBuffers.getOrPut(msg.channel) { MutableStateFlow(emptyList()) }
                    flow.value = flow.value + msg
                    _knownChannels.value = _knownChannels.value + msg.channel
                }
                msg.recipient != null -> {
                    val flow = pmBuffers.getOrPut(msg.sender) { MutableStateFlow(emptyList()) }
                    flow.value = flow.value + msg
                }
            }
        }
    }
}
```

- [ ] **Step 4: Run tests to confirm pass**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.chat.ChatManagerTest" --info
```
Expected: 5 tests PASS.

- [ ] **Step 5: Run all chat logic tests together**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.chat.*" --info
```
Expected: all PASS (ChatParserTest + ChatPollerTest + ChatSenderTest + ChatManagerTest).

- [ ] **Step 6: Commit**

```bash
git add shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatManager.kt \
        shared/src/commonTest/kotlin/net/sourceforge/kolmafia/chat/ChatManagerTest.kt
git commit -m "feat(chat): ChatManager routing with per-channel StateFlow"
```

---

## Task 5: Chat Compose UI Screen

**Files:**
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/chat/ChatScreen.kt`
- Modify: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/App.kt`

Follow the existing Compose patterns: `@Composable fun ChatScreen()` with `koinInject()` inside. Add tab index 5 to `App.kt`'s `NavigationBar` and `when(selectedTab)` block.

No ViewModel — follow the pattern of `AdventureScreen()` (direct injection inside the composable).

- [ ] **Step 1: Implement ChatScreen**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/chat/ChatScreen.kt
package net.sourceforge.kolmafia.ui.chat

import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import net.sourceforge.kolmafia.chat.ChatManager
import net.sourceforge.kolmafia.chat.ChatPoller
import net.sourceforge.kolmafia.chat.ChatSender
import org.koin.compose.koinInject

@Composable
fun ChatScreen(
    chatManager: ChatManager = koinInject(),
    chatPoller: ChatPoller = koinInject(),
    chatSender: ChatSender = koinInject()
) {
    val channels by chatManager.knownChannels.collectAsState()
    var activeChannel by remember { mutableStateOf("clan") }
    val messages by chatManager.channelFlow(activeChannel).collectAsState()
    var input by remember { mutableStateOf("") }
    val scope = rememberCoroutineScope()

    // Start polling when screen is active
    DisposableEffect(Unit) {
        chatPoller.onMessages { chatManager.dispatch(it) }
        chatPoller.start()
        onDispose { chatPoller.stop() }
    }

    Row(Modifier.fillMaxSize()) {
        // Channel sidebar
        LazyColumn(
            Modifier
                .width(120.dp)
                .fillMaxHeight()
                .padding(4.dp)
        ) {
            val channelList = (setOf("clan") + channels).toList()
            items(channelList) { channel ->
                Text(
                    text = "#$channel",
                    style = MaterialTheme.typography.bodyMedium,
                    color = if (channel == activeChannel)
                        MaterialTheme.colorScheme.primary
                    else
                        MaterialTheme.colorScheme.onSurface,
                    modifier = Modifier
                        .fillMaxWidth()
                        .clickable { activeChannel = channel }
                        .padding(horizontal = 8.dp, vertical = 6.dp)
                )
            }
        }

        VerticalDivider()

        // Message list + input
        Column(Modifier.fillMaxSize()) {
            val listState = rememberLazyListState()
            LaunchedEffect(messages.size) {
                if (messages.isNotEmpty()) listState.animateScrollToItem(messages.lastIndex)
            }

            LazyColumn(
                state = listState,
                modifier = Modifier
                    .weight(1f)
                    .padding(horizontal = 8.dp)
            ) {
                items(messages) { msg ->
                    val prefix = if (msg.isAction) "* ${msg.sender}" else "<${msg.sender}>"
                    Text(
                        text = "$prefix ${msg.content}",
                        style = MaterialTheme.typography.bodySmall,
                        modifier = Modifier.padding(vertical = 2.dp)
                    )
                }
            }

            Row(
                Modifier.padding(8.dp),
                horizontalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                OutlinedTextField(
                    value = input,
                    onValueChange = { input = it },
                    modifier = Modifier.weight(1f),
                    placeholder = { Text("Message #$activeChannel") },
                    singleLine = true
                )
                Button(
                    onClick = {
                        val text = input.trim()
                        if (text.isNotEmpty()) {
                            kotlinx.coroutines.CoroutineScope(
                                kotlinx.coroutines.Dispatchers.Main
                            ).launch {
                                chatSender.send(channel = activeChannel, message = text)
                            }
                            input = ""
                        }
                    }
                ) { Text("Send") }
            }
        }
    }
}
```

- [ ] **Step 2: Add Chat tab to App.kt**

Open `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/App.kt`.

Add import at top:
```kotlin
import androidx.compose.material.icons.filled.Chat
import net.sourceforge.kolmafia.ui.chat.ChatScreen
```

In the `NavigationBar { ... }` block, after the Familiars item, add:
```kotlin
NavigationBarItem(
    selected = selectedTab == 5,
    onClick = { selectedTab = 5 },
    icon = { Icon(Icons.Default.Chat, "Chat") },
    label = { Text("Chat") }
)
```

In the `when (selectedTab) { ... }` block, add:
```kotlin
5 -> ChatScreen()
```

- [ ] **Step 3: Build to verify no compile errors**

```
./gradlew :shared:compileKotlinJvm
```
Expected: BUILD SUCCESSFUL.

- [ ] **Step 4: Commit**

```bash
git add shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/chat/ChatScreen.kt \
        shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/App.kt
git commit -m "feat(chat): ChatScreen Compose UI with channel list, messages, and send input"
```

---

## Task 6: ItemStack, ShopRow, CoinmasterData, CoinmasterRegistry

**Files:**
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/ItemStack.kt`
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/ShopRow.kt`
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/CoinmasterData.kt`
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/CoinmasterRegistry.kt`
- Create: `shared/src/commonTest/kotlin/net/sourceforge/kolmafia/shop/CoinmasterRegistryTest.kt`

**Important:** Do NOT reuse `AdventureResult` for shop costs. `AdventureResult` is a sealed class for combat/adventure outcomes (`Combat`, `NonCombat`, `Choice`). Shop item costs need a new `ItemStack(itemId: Int, count: Int, isMeat: Boolean)` data class.

Data for the registry is sourced by studying the desktop `CoinmasterRegistry.java` — include at least Dimemaster ("dmt") and The Shore Gift Shop ("shore").

- [ ] **Step 1: Write the failing test**

```kotlin
// shared/src/commonTest/kotlin/net/sourceforge/kolmafia/shop/CoinmasterRegistryTest.kt
package net.sourceforge.kolmafia.shop

import kotlin.test.*

class CoinmasterRegistryTest {

    @Test
    fun registry_isNonEmpty() {
        assertTrue(CoinmasterRegistry.all.isNotEmpty())
    }

    @Test
    fun findByNickname_dmt_returnsDimemaster() {
        val master = CoinmasterRegistry.findByNickname("dmt")
        assertNotNull(master)
        assertEquals("Dimemaster", master.masterName)
    }

    @Test
    fun findByShopId_returnsSameMaster() {
        val dmt = CoinmasterRegistry.findByNickname("dmt")!!
        val byId = CoinmasterRegistry.findByShopId(dmt.shopId!!)
        assertNotNull(byId)
        assertEquals(dmt.masterName, byId.masterName)
    }

    @Test
    fun findByNickname_unknown_returnsNull() {
        assertNull(CoinmasterRegistry.findByNickname("notacoinmaster"))
    }

    @Test
    fun dimemaster_hasBuyItems() {
        val dmt = CoinmasterRegistry.findByNickname("dmt")!!
        assertTrue(dmt.buyItems.isNotEmpty(), "Expected buy items for Dimemaster")
    }

    @Test
    fun shopRow_meatCost_isMeatTrue() {
        val meatRow = ShopRow(
            rowId = 1,
            item = ItemStack(itemId = 1, count = 1),
            costs = listOf(ItemStack(itemId = -1, count = 500, isMeat = true))
        )
        assertTrue(meatRow.isMeatPurchase)
    }

    @Test
    fun shopRow_tokenCost_isMeatFalse() {
        val tokenRow = ShopRow(
            rowId = 1,
            item = ItemStack(itemId = 1, count = 1),
            costs = listOf(ItemStack(itemId = 46, count = 1, isMeat = false))
        )
        assertFalse(tokenRow.isMeatPurchase)
    }
}
```

- [ ] **Step 2: Run test to confirm fails**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.shop.CoinmasterRegistryTest" --info
```
Expected: FAIL.

- [ ] **Step 3: Implement ItemStack**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/ItemStack.kt
package net.sourceforge.kolmafia.shop

data class ItemStack(
    val itemId: Int,
    val count: Int,
    val isMeat: Boolean = false
)
```

- [ ] **Step 4: Implement ShopRow**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/ShopRow.kt
package net.sourceforge.kolmafia.shop

data class ShopRow(
    val rowId: Int,
    val item: ItemStack,
    val costs: List<ItemStack>
) {
    val isMeatPurchase: Boolean
        get() = costs.size == 1 && costs[0].isMeat
}
```

- [ ] **Step 5: Implement CoinmasterData**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/CoinmasterData.kt
package net.sourceforge.kolmafia.shop

data class CoinmasterData(
    val masterName: String,
    val nickname: String,
    val token: String?,
    val shopId: String?,
    val buyItems: List<ShopRow>,
    val sellItems: List<ShopRow>
)
```

- [ ] **Step 6: Implement CoinmasterRegistry**

Data values sourced from `CoinmasterRegistry.java` in the desktop project (`src/net/sourceforge/kolmafia/CoinmasterRegistry.java`). Item IDs sourced from `itemdescs.txt` / `CoinmasterData` constructor calls in that file.

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/CoinmasterRegistry.kt
package net.sourceforge.kolmafia.shop

object CoinmasterRegistry {

    val all: List<CoinmasterData> by lazy { buildRegistry() }

    fun findByNickname(nickname: String): CoinmasterData? =
        all.firstOrNull { it.nickname.equals(nickname, ignoreCase = true) }

    fun findByShopId(shopId: String): CoinmasterData? =
        all.firstOrNull { it.shopId == shopId }

    private fun buildRegistry(): List<CoinmasterData> = listOf(
        CoinmasterData(
            masterName = "Dimemaster",
            nickname = "dmt",
            token = "Mr. Accessory",
            shopId = "dmt",
            buyItems = listOf(
                ShopRow(rowId = 1,
                    item = ItemStack(itemId = 2764, count = 1),   // ten-percent bonus
                    costs = listOf(ItemStack(itemId = 46, count = 5)))  // Mr. A = item 46
            ),
            sellItems = emptyList()
        ),
        CoinmasterData(
            masterName = "The Shore, Inc. Gift Shop",
            nickname = "shore",
            token = "Shore Inc. Ship Trip Scrip",
            shopId = "shore",
            buyItems = listOf(
                ShopRow(rowId = 1,
                    item = ItemStack(itemId = 266, count = 1),    // stuffed cocoabo
                    costs = listOf(ItemStack(itemId = 667, count = 1))) // Ship Trip Scrip = 667
            ),
            sellItems = emptyList()
        ),
        CoinmasterData(
            masterName = "The Bounty Hunter Hunter",
            nickname = "bhh",
            token = "lucre",
            shopId = "bhh",
            buyItems = listOf(
                ShopRow(rowId = 1,
                    item = ItemStack(itemId = 3485, count = 1),   // bounty-hunting rifle
                    costs = listOf(ItemStack(itemId = 3476, count = 20))) // lucre = 3476
            ),
            sellItems = emptyList()
        )
    )
}
```

- [ ] **Step 7: Run tests to confirm pass**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.shop.CoinmasterRegistryTest" --info
```
Expected: 7 tests PASS.

- [ ] **Step 8: Commit**

```bash
git add shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/ \
        shared/src/commonTest/kotlin/net/sourceforge/kolmafia/shop/CoinmasterRegistryTest.kt
git commit -m "feat(shop): ItemStack, ShopRow, CoinmasterData, CoinmasterRegistry"
```

---

## Task 7: ShopRequest and CoinmasterRequest

**Files:**
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/ShopRequest.kt`
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/CoinmasterRequest.kt`
- Create: `shared/src/commonTest/kotlin/net/sourceforge/kolmafia/shop/ShopRequestTest.kt`
- Create: `shared/src/commonTest/kotlin/net/sourceforge/kolmafia/shop/CoinmasterRequestTest.kt`

Both POST to `$KOL_BASE_URL/shop.php`. Follow the `SkillCastRequest` pattern: take `HttpClient` constructor param, return `Result<String>`.

- [ ] **Step 1: Write the failing tests**

```kotlin
// shared/src/commonTest/kotlin/net/sourceforge/kolmafia/shop/ShopRequestTest.kt
package net.sourceforge.kolmafia.shop

import io.ktor.client.*
import io.ktor.client.engine.mock.*
import io.ktor.http.*
import kotlinx.coroutines.test.runTest
import kotlin.test.*

class ShopRequestTest {

    private val successHtml = "<html><body>You acquire an item: <b>stuffed cocoabo</b></body></html>"

    private fun captureClient(): Pair<HttpClient, MutableList<String>> {
        val bodies = mutableListOf<String>()
        val engine = MockEngine { request ->
            bodies += request.body.toByteArray().decodeToString()
            respond(successHtml, HttpStatusCode.OK)
        }
        return HttpClient(engine) to bodies
    }

    @Test
    fun buy_sendsCorrectFormFields() = runTest {
        val (client, bodies) = captureClient()
        val request = ShopRequest(client)

        request.buy(shopId = "shore", rowId = 1, quantity = 2)

        val body = bodies[0]
        assertTrue(body.contains("whichshop=shore"), "body: $body")
        assertTrue(body.contains("whichrow=1"), "body: $body")
        assertTrue(body.contains("quantity=2"), "body: $body")
        assertTrue(body.contains("action=buyitem"), "body: $body")
    }

    @Test
    fun buy_returnsSuccess() = runTest {
        val (client, _) = captureClient()
        val result = ShopRequest(client).buy(shopId = "shore", rowId = 1, quantity = 1)
        assertTrue(result.isSuccess)
    }

    @Test
    fun buy_networkError_returnsFailure() = runTest {
        val engine = MockEngine { throw Exception("network error") }
        val result = ShopRequest(HttpClient(engine)).buy("shore", 1, 1)
        assertTrue(result.isFailure)
    }
}
```

```kotlin
// shared/src/commonTest/kotlin/net/sourceforge/kolmafia/shop/CoinmasterRequestTest.kt
package net.sourceforge.kolmafia.shop

import io.ktor.client.*
import io.ktor.client.engine.mock.*
import io.ktor.http.*
import kotlinx.coroutines.test.runTest
import kotlin.test.*

class CoinmasterRequestTest {

    private fun mockClient(body: String = "<html>success</html>"): HttpClient {
        val engine = MockEngine { respond(body, HttpStatusCode.OK) }
        return HttpClient(engine)
    }

    @Test
    fun buy_shopIdCoinmaster_returnsSuccess() = runTest {
        val dmt = CoinmasterRegistry.findByNickname("dmt")!!
        val result = CoinmasterRequest(mockClient()).buy(dmt, rowId = 1, quantity = 1)
        assertTrue(result.isSuccess)
    }

    @Test
    fun buy_noShopId_returnsFailure() = runTest {
        val noShop = CoinmasterData("Test", "test", null, null, emptyList(), emptyList())
        val result = CoinmasterRequest(mockClient()).buy(noShop, rowId = 1, quantity = 1)
        assertTrue(result.isFailure)
    }

    @Test
    fun sell_returnsSuccess() = runTest {
        val dmt = CoinmasterRegistry.findByNickname("dmt")!!
        val result = CoinmasterRequest(mockClient()).sell(dmt, rowId = 1, quantity = 1)
        assertTrue(result.isSuccess)
    }
}
```

- [ ] **Step 2: Run tests to confirm fail**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.shop.ShopRequestTest,net.sourceforge.kolmafia.shop.CoinmasterRequestTest" --info
```
Expected: FAIL.

- [ ] **Step 3: Implement ShopRequest**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/ShopRequest.kt
package net.sourceforge.kolmafia.shop

import io.ktor.client.*
import io.ktor.client.request.forms.*
import io.ktor.client.statement.*
import io.ktor.http.*
import net.sourceforge.kolmafia.http.KOL_BASE_URL

class ShopRequest(private val client: HttpClient) {

    suspend fun buy(shopId: String, rowId: Int, quantity: Int): Result<String> = try {
        val response = client.submitForm(
            url = "$KOL_BASE_URL/shop.php",
            formParameters = parameters {
                append("whichshop", shopId)
                append("action", "buyitem")
                append("whichrow", rowId.toString())
                append("quantity", quantity.toString())
                append("ajax", "1")
            }
        )
        Result.success(response.bodyAsText())
    } catch (e: Exception) {
        Result.failure(e)
    }
}
```

- [ ] **Step 4: Implement CoinmasterRequest**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/CoinmasterRequest.kt
package net.sourceforge.kolmafia.shop

import io.ktor.client.*
import io.ktor.client.request.forms.*
import io.ktor.client.statement.*
import io.ktor.http.*
import net.sourceforge.kolmafia.http.KOL_BASE_URL

class CoinmasterRequest(private val client: HttpClient) {

    suspend fun buy(coinmaster: CoinmasterData, rowId: Int, quantity: Int): Result<String> {
        val shopId = coinmaster.shopId
            ?: return Result.failure(IllegalArgumentException("${coinmaster.masterName} has no shopId"))
        return try {
            val response = client.submitForm(
                url = "$KOL_BASE_URL/shop.php",
                formParameters = parameters {
                    append("whichshop", shopId)
                    append("action", "buyitem")
                    append("whichrow", rowId.toString())
                    append("quantity", quantity.toString())
                    append("ajax", "1")
                }
            )
            Result.success(response.bodyAsText())
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    suspend fun sell(coinmaster: CoinmasterData, rowId: Int, quantity: Int): Result<String> {
        val shopId = coinmaster.shopId
            ?: return Result.failure(IllegalArgumentException("${coinmaster.masterName} has no shopId"))
        return try {
            val response = client.submitForm(
                url = "$KOL_BASE_URL/shop.php",
                formParameters = parameters {
                    append("whichshop", shopId)
                    append("action", "sellitem")
                    append("whichrow", rowId.toString())
                    append("quantity", quantity.toString())
                    append("ajax", "1")
                }
            )
            Result.success(response.bodyAsText())
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

- [ ] **Step 5: Run tests to confirm pass**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.shop.ShopRequestTest,net.sourceforge.kolmafia.shop.CoinmasterRequestTest" --info
```
Expected: 6 tests PASS.

- [ ] **Step 6: Commit**

```bash
git add shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/ShopRequest.kt \
        shared/src/commonMain/kotlin/net/sourceforge/kolmafia/shop/CoinmasterRequest.kt \
        shared/src/commonTest/kotlin/net/sourceforge/kolmafia/shop/
git commit -m "feat(shop): ShopRequest and CoinmasterRequest Ktor wrappers"
```

---

## Task 8: Mall — Listing, Search, Purchase

**Files:**
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/mall/MallListing.kt`
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/mall/MallSearchRequest.kt`
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/mall/MallPurchaseRequest.kt`
- Create: `shared/src/commonTest/kotlin/net/sourceforge/kolmafia/mall/MallSearchRequestTest.kt`
- Create: `shared/src/commonTest/kotlin/net/sourceforge/kolmafia/mall/MallPurchaseRequestTest.kt`

Desktop: `MallSearchRequest` POSTs to `mall.php`, parses HTML for listings. `MallPurchaseRequest` POSTs to `mall.php` with `whichstore`. Both return `Result<T>`.

- [ ] **Step 1: Write the failing tests**

```kotlin
// shared/src/commonTest/kotlin/net/sourceforge/kolmafia/mall/MallSearchRequestTest.kt
package net.sourceforge.kolmafia.mall

import io.ktor.client.*
import io.ktor.client.engine.mock.*
import io.ktor.http.*
import kotlinx.coroutines.test.runTest
import kotlin.test.*

class MallSearchRequestTest {

    // Minimal HTML that matches the pattern we parse for store IDs and prices
    private val searchHtml = """
        <html><body>
        <a href="mallstore.php?whichstore=12345">Bob's Shop</a>
        <b>500</b> Meat<br>
        Quantity: 3<br>
        <a href="mallstore.php?whichstore=67890">Alice's Shop</a>
        <b>450</b> Meat<br>
        Quantity: 10<br>
        </body></html>
    """.trimIndent()

    @Test
    fun search_parsesListingsFromHtml() = runTest {
        val engine = MockEngine { respond(searchHtml, HttpStatusCode.OK) }
        val request = MallSearchRequest(HttpClient(engine))

        val listings = request.search(itemName = "fuzzy dice", limit = 5)

        assertEquals(2, listings.size)
        assertEquals(12345, listings[0].shopId)
        assertEquals(500L, listings[0].price)
        assertEquals(67890, listings[1].shopId)
        assertEquals(450L, listings[1].price)
    }

    @Test
    fun search_noResults_returnsEmpty() = runTest {
        val engine = MockEngine { respond("<html><body>No results.</body></html>", HttpStatusCode.OK) }
        val request = MallSearchRequest(HttpClient(engine))

        val listings = request.search(itemName = "zzz_nonexistent", limit = 5)

        assertTrue(listings.isEmpty())
    }

    @Test
    fun search_networkError_returnsEmpty() = runTest {
        val engine = MockEngine { throw Exception("network error") }
        val request = MallSearchRequest(HttpClient(engine))

        val listings = request.search(itemName = "anything", limit = 5)

        assertTrue(listings.isEmpty())
    }
}
```

```kotlin
// shared/src/commonTest/kotlin/net/sourceforge/kolmafia/mall/MallPurchaseRequestTest.kt
package net.sourceforge.kolmafia.mall

import io.ktor.client.*
import io.ktor.client.engine.mock.*
import io.ktor.http.*
import kotlinx.coroutines.test.runTest
import kotlin.test.*

class MallPurchaseRequestTest {

    @Test
    fun buy_sendsCorrectFormFields() = runTest {
        val captured = mutableListOf<String>()
        val engine = MockEngine { request ->
            captured += request.body.toByteArray().decodeToString()
            respond("<html>You acquire: fuzzy dice</html>", HttpStatusCode.OK)
        }
        val request = MallPurchaseRequest(HttpClient(engine))

        request.buy(shopId = 12345, itemId = 799, quantity = 1, price = 500L)

        val body = captured[0]
        assertTrue(body.contains("whichstore=12345"), "body: $body")
        assertTrue(body.contains("itemid=799"), "body: $body")
        assertTrue(body.contains("quantity=1"), "body: $body")
    }

    @Test
    fun buy_returnsSuccess() = runTest {
        val engine = MockEngine { respond("<html>success</html>", HttpStatusCode.OK) }
        val result = MallPurchaseRequest(HttpClient(engine))
            .buy(shopId = 12345, itemId = 799, quantity = 1, price = 500L)
        assertTrue(result.isSuccess)
    }

    @Test
    fun buy_networkError_returnsFailure() = runTest {
        val engine = MockEngine { throw Exception("network error") }
        val result = MallPurchaseRequest(HttpClient(engine))
            .buy(shopId = 12345, itemId = 799, quantity = 1, price = 500L)
        assertTrue(result.isFailure)
    }
}
```

- [ ] **Step 2: Run tests to confirm fail**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.mall.MallSearchRequestTest,net.sourceforge.kolmafia.mall.MallPurchaseRequestTest" --info
```
Expected: FAIL.

- [ ] **Step 3: Implement MallListing**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/mall/MallListing.kt
package net.sourceforge.kolmafia.mall

data class MallListing(
    val shopId: Int,
    val shopName: String,
    val itemId: Int,
    val price: Long,
    val quantity: Int
)
```

- [ ] **Step 4: Implement MallSearchRequest**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/mall/MallSearchRequest.kt
package net.sourceforge.kolmafia.mall

import io.ktor.client.*
import io.ktor.client.request.forms.*
import io.ktor.client.statement.*
import io.ktor.http.*
import net.sourceforge.kolmafia.http.KOL_BASE_URL

class MallSearchRequest(private val client: HttpClient) {

    suspend fun search(itemName: String, limit: Int): List<MallListing> = try {
        val html = client.submitForm(
            url = "$KOL_BASE_URL/mall.php",
            formParameters = parameters {
                append("pudnuggler", itemName)
                append("justitems", "0")
                append("sortresultsby", "price")
                append("action", "searchmall")
            }
        ).bodyAsText()
        parseMallHtml(html, limit)
    } catch (_: Exception) {
        emptyList()
    }

    private fun parseMallHtml(html: String, limit: Int): List<MallListing> {
        val storePattern = Regex("""mallstore\.php\?whichstore=(\d+)""")
        val pricePattern = Regex("""<b>(\d+)</b>\s*Meat""")
        val qtyPattern = Regex("""Quantity:\s*(\d+)""")

        val storeIds = storePattern.findAll(html).map { it.groupValues[1].toInt() }.toList()
        val prices = pricePattern.findAll(html).map { it.groupValues[1].toLong() }.toList()
        val quantities = qtyPattern.findAll(html).map { it.groupValues[1].toInt() }.toList()

        return storeIds.indices
            .take(limit)
            .mapNotNull { i ->
                val shopId = storeIds.getOrNull(i) ?: return@mapNotNull null
                val price = prices.getOrNull(i) ?: return@mapNotNull null
                val qty = quantities.getOrNull(i) ?: 0
                MallListing(shopId = shopId, shopName = "", itemId = 0,
                    price = price, quantity = qty)
            }
    }
}
```

- [ ] **Step 5: Implement MallPurchaseRequest**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/mall/MallPurchaseRequest.kt
package net.sourceforge.kolmafia.mall

import io.ktor.client.*
import io.ktor.client.request.forms.*
import io.ktor.client.statement.*
import io.ktor.http.*
import net.sourceforge.kolmafia.http.KOL_BASE_URL

class MallPurchaseRequest(private val client: HttpClient) {

    suspend fun buy(shopId: Int, itemId: Int, quantity: Int, price: Long): Result<String> = try {
        val response = client.submitForm(
            url = "$KOL_BASE_URL/mall.php",
            formParameters = parameters {
                append("whichstore", shopId.toString())
                append("itemid", itemId.toString())
                append("quantity", quantity.toString())
                append("ajax", "1")
            }
        )
        Result.success(response.bodyAsText())
    } catch (e: Exception) {
        Result.failure(e)
    }
}
```

- [ ] **Step 6: Run tests to confirm pass**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.mall.MallSearchRequestTest,net.sourceforge.kolmafia.mall.MallPurchaseRequestTest" --info
```
Expected: 6 tests PASS.

- [ ] **Step 7: Commit**

```bash
git add shared/src/commonMain/kotlin/net/sourceforge/kolmafia/mall/ \
        shared/src/commonTest/kotlin/net/sourceforge/kolmafia/mall/
git commit -m "feat(mall): MallListing, MallSearchRequest, MallPurchaseRequest"
```

---

## Task 9: MallPriceManager — In-Memory Price Cache

**Files:**
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/mall/MallPriceManager.kt`
- Create: `shared/src/commonTest/kotlin/net/sourceforge/kolmafia/mall/MallPriceManagerTest.kt`

**No SQLDelight** — this project uses in-memory state throughout. Use a `HashMap` with a timestamp per entry and an injectable `Clock` interface for testability (same pattern as the Java `MallPriceManager.clock` field).

- [ ] **Step 1: Write the failing test**

```kotlin
// shared/src/commonTest/kotlin/net/sourceforge/kolmafia/mall/MallPriceManagerTest.kt
package net.sourceforge.kolmafia.mall

import kotlin.test.*

class MallPriceManagerTest {

    private fun manager(nowSeconds: Long = 1_000_000L): Pair<MallPriceManager, MallPriceManager.TestClock> {
        val clock = MallPriceManager.TestClock(nowSeconds)
        return MallPriceManager(clock) to clock
    }

    @Test
    fun cacheMiss_returnsNull() {
        val (mgr, _) = manager()
        assertNull(mgr.getCachedPrice(itemId = 1))
    }

    @Test
    fun cachedPrice_withinTtl_returned() {
        val (mgr, _) = manager()
        mgr.cachePrice(itemId = 1, price = 500L, quantity = 3, shopId = 12345)

        val cached = mgr.getCachedPrice(itemId = 1)
        assertNotNull(cached)
        assertEquals(500L, cached.price)
        assertEquals(12345, cached.shopId)
    }

    @Test
    fun cachedPrice_expired_returnsNull() {
        val (mgr, clock) = manager()
        mgr.cachePrice(itemId = 1, price = 500L, quantity = 3, shopId = 12345)

        clock.nowSeconds += MallPriceManager.TTL_SECONDS + 1

        assertNull(mgr.getCachedPrice(itemId = 1))
    }

    @Test
    fun upsert_overwritesStaleEntry() {
        val (mgr, _) = manager()
        mgr.cachePrice(itemId = 1, price = 500L, quantity = 3, shopId = 12345)
        mgr.cachePrice(itemId = 1, price = 450L, quantity = 10, shopId = 67890)

        assertEquals(450L, mgr.getCachedPrice(itemId = 1)?.price)
        assertEquals(10, mgr.getCachedPrice(itemId = 1)?.quantity)
    }
}
```

- [ ] **Step 2: Run test to confirm fails**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.mall.MallPriceManagerTest" --info
```
Expected: FAIL.

- [ ] **Step 3: Implement MallPriceManager**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/mall/MallPriceManager.kt
package net.sourceforge.kolmafia.mall

class MallPriceManager(private val clock: Clock = SystemClock) {

    interface Clock {
        val nowSeconds: Long
    }

    object SystemClock : Clock {
        override val nowSeconds: Long
            get() = kotlinx.datetime.Clock.System.now().epochSeconds
    }

    class TestClock(override var nowSeconds: Long) : Clock

    companion object {
        const val TTL_SECONDS = 3_600L
    }

    data class CachedPrice(val price: Long, val quantity: Int, val shopId: Int)

    private data class Entry(val cached: CachedPrice, val cachedAt: Long)

    private val cache = mutableMapOf<Int, Entry>()

    fun cachePrice(itemId: Int, price: Long, quantity: Int, shopId: Int) {
        cache[itemId] = Entry(
            cached = CachedPrice(price = price, quantity = quantity, shopId = shopId),
            cachedAt = clock.nowSeconds
        )
    }

    fun getCachedPrice(itemId: Int): CachedPrice? {
        val entry = cache[itemId] ?: return null
        if (clock.nowSeconds - entry.cachedAt > TTL_SECONDS) return null
        return entry.cached
    }
}
```

Note: `kotlinx.datetime` is available — add to `shared/build.gradle.kts` if not already present:
```kotlin
implementation("org.jetbrains.kotlinx:kotlinx-datetime:0.6.0")
```

If it's already there (check the existing build file), skip this step.

- [ ] **Step 4: Run tests to confirm pass**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.mall.MallPriceManagerTest" --info
```
Expected: 4 tests PASS.

- [ ] **Step 5: Commit**

```bash
git add shared/src/commonMain/kotlin/net/sourceforge/kolmafia/mall/MallPriceManager.kt \
        shared/src/commonTest/kotlin/net/sourceforge/kolmafia/mall/MallPriceManagerTest.kt
git commit -m "feat(mall): MallPriceManager with injectable clock and TTL cache"
```

---

## Task 10: Shop and Mall Compose UI

**Files:**
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/shop/ShopScreen.kt`
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/mall/MallScreen.kt`
- Modify: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/App.kt`

Follow existing screen pattern: `@Composable fun ShopScreen()` with `koinInject()` inside. Add tabs 6 (Shop) and 7 (Mall) to `App.kt`. Use `rememberCoroutineScope()` for launching purchases from button clicks.

- [ ] **Step 1: Implement ShopScreen**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/shop/ShopScreen.kt
package net.sourceforge.kolmafia.ui.shop

import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import kotlinx.coroutines.launch
import net.sourceforge.kolmafia.shop.CoinmasterData
import net.sourceforge.kolmafia.shop.CoinmasterRegistry
import net.sourceforge.kolmafia.shop.CoinmasterRequest
import net.sourceforge.kolmafia.shop.ShopRow
import org.koin.compose.koinInject

@Composable
fun ShopScreen(coinmasterRequest: CoinmasterRequest = koinInject()) {
    val scope = rememberCoroutineScope()
    var selectedMaster by remember { mutableStateOf<CoinmasterData?>(null) }
    var statusMessage by remember { mutableStateOf("") }

    Row(Modifier.fillMaxSize()) {
        // Coinmaster list
        LazyColumn(
            Modifier
                .width(160.dp)
                .fillMaxHeight()
                .padding(4.dp)
        ) {
            items(CoinmasterRegistry.all) { master ->
                Text(
                    text = master.masterName,
                    style = MaterialTheme.typography.bodyMedium,
                    color = if (master == selectedMaster)
                        MaterialTheme.colorScheme.primary
                    else
                        MaterialTheme.colorScheme.onSurface,
                    modifier = Modifier
                        .fillMaxWidth()
                        .clickable { selectedMaster = master; statusMessage = "" }
                        .padding(8.dp)
                )
            }
        }

        VerticalDivider()

        Column(Modifier.fillMaxSize().padding(8.dp)) {
            if (statusMessage.isNotEmpty()) {
                Text(statusMessage, color = MaterialTheme.colorScheme.primary,
                    modifier = Modifier.padding(bottom = 8.dp))
            }

            val master = selectedMaster
            if (master == null) {
                Text("Select a coinmaster", style = MaterialTheme.typography.bodyMedium)
            } else {
                Text(master.masterName, style = MaterialTheme.typography.titleMedium,
                    modifier = Modifier.padding(bottom = 8.dp))
                LazyColumn {
                    items(master.buyItems) { row ->
                        ShopRowItem(row = row, onBuy = {
                            scope.launch {
                                val result = coinmasterRequest.buy(master, row.rowId, 1)
                                statusMessage = if (result.isSuccess) "Purchased!" else "Purchase failed"
                            }
                        })
                    }
                }
            }
        }
    }
}

@Composable
private fun ShopRowItem(row: ShopRow, onBuy: () -> Unit) {
    Row(
        Modifier.fillMaxWidth().padding(vertical = 4.dp),
        horizontalArrangement = Arrangement.SpaceBetween,
        verticalAlignment = Alignment.CenterVertically
    ) {
        Column(Modifier.weight(1f)) {
            Text("Item #${row.item.itemId}", style = MaterialTheme.typography.bodyMedium)
            Text(
                text = row.costs.joinToString { c ->
                    if (c.isMeat) "${c.count} Meat" else "${c.count}x #${c.itemId}"
                },
                style = MaterialTheme.typography.bodySmall,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
        }
        Button(onClick = onBuy) { Text("Buy") }
    }
}
```

- [ ] **Step 2: Implement MallScreen**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/mall/MallScreen.kt
package net.sourceforge.kolmafia.ui.mall

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import kotlinx.coroutines.launch
import net.sourceforge.kolmafia.mall.MallListing
import net.sourceforge.kolmafia.mall.MallPurchaseRequest
import net.sourceforge.kolmafia.mall.MallSearchRequest
import org.koin.compose.koinInject

@Composable
fun MallScreen(
    searchRequest: MallSearchRequest = koinInject(),
    purchaseRequest: MallPurchaseRequest = koinInject()
) {
    val scope = rememberCoroutineScope()
    var query by remember { mutableStateOf("") }
    var listings by remember { mutableStateOf<List<MallListing>>(emptyList()) }
    var isLoading by remember { mutableStateOf(false) }
    var statusMessage by remember { mutableStateOf("") }

    Column(Modifier.fillMaxSize().padding(16.dp)) {
        Row(horizontalArrangement = Arrangement.spacedBy(8.dp),
            verticalAlignment = Alignment.CenterVertically) {
            OutlinedTextField(
                value = query,
                onValueChange = { query = it },
                modifier = Modifier.weight(1f),
                placeholder = { Text("Search the mall…") },
                singleLine = true
            )
            Button(onClick = {
                scope.launch {
                    isLoading = true
                    statusMessage = ""
                    listings = searchRequest.search(query.trim(), limit = 20)
                    isLoading = false
                }
            }) { Text("Search") }
        }

        if (statusMessage.isNotEmpty()) {
            Text(statusMessage, color = MaterialTheme.colorScheme.primary,
                modifier = Modifier.padding(top = 4.dp))
        }

        Spacer(Modifier.height(8.dp))

        if (isLoading) {
            CircularProgressIndicator(Modifier.align(Alignment.CenterHorizontally))
        } else {
            LazyColumn(verticalArrangement = Arrangement.spacedBy(4.dp)) {
                items(listings) { listing ->
                    MallListingCard(listing = listing, onBuy = {
                        scope.launch {
                            val result = purchaseRequest.buy(
                                listing.shopId, listing.itemId, 1, listing.price)
                            statusMessage = if (result.isSuccess) "Purchased!" else "Purchase failed"
                        }
                    })
                }
            }
        }
    }
}

@Composable
private fun MallListingCard(listing: MallListing, onBuy: () -> Unit) {
    Card(Modifier.fillMaxWidth()) {
        Row(
            Modifier.padding(12.dp).fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.CenterVertically
        ) {
            Column {
                Text("Item #${listing.itemId}", style = MaterialTheme.typography.bodyMedium)
                Text("Shop #${listing.shopId}",
                    style = MaterialTheme.typography.bodySmall,
                    color = MaterialTheme.colorScheme.onSurfaceVariant)
            }
            Column(horizontalAlignment = Alignment.End) {
                Text("${listing.price} Meat", style = MaterialTheme.typography.bodyMedium)
                Text("Qty: ${listing.quantity}", style = MaterialTheme.typography.bodySmall)
                Button(onClick = onBuy) { Text("Buy") }
            }
        }
    }
}
```

- [ ] **Step 3: Add Shop and Mall tabs to App.kt**

Open `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/App.kt`.

Add imports:
```kotlin
import androidx.compose.material.icons.filled.ShoppingCart
import androidx.compose.material.icons.filled.Store
import net.sourceforge.kolmafia.ui.mall.MallScreen
import net.sourceforge.kolmafia.ui.shop.ShopScreen
```

In `NavigationBar`, after tab 5 (Chat), add:
```kotlin
NavigationBarItem(
    selected = selectedTab == 6,
    onClick = { selectedTab = 6 },
    icon = { Icon(Icons.Default.Store, "Shop") },
    label = { Text("Shop") }
)
NavigationBarItem(
    selected = selectedTab == 7,
    onClick = { selectedTab = 7 },
    icon = { Icon(Icons.Default.ShoppingCart, "Mall") },
    label = { Text("Mall") }
)
```

In `when (selectedTab)`, add:
```kotlin
6 -> ShopScreen()
7 -> MallScreen()
```

- [ ] **Step 4: Build to verify no compile errors**

```
./gradlew :shared:compileKotlinJvm
```
Expected: BUILD SUCCESSFUL.

- [ ] **Step 5: Commit**

```bash
git add shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/shop/ShopScreen.kt \
        shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/mall/MallScreen.kt \
        shared/src/commonMain/kotlin/net/sourceforge/kolmafia/ui/App.kt
git commit -m "feat(ui): ShopScreen and MallScreen with Shop/Mall tabs in App"
```

---

## Task 11: BuffCost, BuffBotDatabase, BuffBotManager

**Files:**
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/buffbot/BuffCost.kt`
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/buffbot/BuffBotDatabase.kt`
- Create: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/buffbot/BuffBotManager.kt`
- Create: `shared/src/commonTest/kotlin/net/sourceforge/kolmafia/buffbot/BuffBotManagerTest.kt`

**Scope:** Buff bot *sending* only — request a buff from an existing buff bot by sending a PM via `ChatSender`. Format: `/msg <botName> <buffId> <turns>`. Buff bot hosting (running as server) is out of scope.

- [ ] **Step 1: Write the failing test**

```kotlin
// shared/src/commonTest/kotlin/net/sourceforge/kolmafia/buffbot/BuffBotManagerTest.kt
package net.sourceforge.kolmafia.buffbot

import io.ktor.client.*
import io.ktor.client.engine.mock.*
import io.ktor.http.*
import kotlinx.coroutines.test.runTest
import net.sourceforge.kolmafia.chat.ChatSender
import kotlin.test.*

class BuffBotManagerTest {

    private fun makeSenderCapturing(): Pair<ChatSender, MutableList<String>> {
        val sent = mutableListOf<String>()
        val engine = MockEngine { request ->
            sent += request.body.toByteArray().decodeToString()
            respond("{}", HttpStatusCode.OK)
        }
        return ChatSender(HttpClient(engine)) to sent
    }

    @Test
    fun requestBuff_sendsCorrectPm() = runTest {
        val (sender, sent) = makeSenderCapturing()
        val db = BuffBotDatabase(listOf(
            BuffCost(buffId = 3004, buffName = "Empathy", meatCost = 100L, turns = 10)
        ))
        val mgr = BuffBotManager(chatSender = sender, database = db)

        mgr.requestBuff(botName = "OakBot", buffId = 3004, turns = 10)

        assertEquals(1, sent.size)
        assertTrue(sent[0].contains("OakBot"), "body: ${sent[0]}")
        assertTrue(sent[0].contains("3004"), "body: ${sent[0]}")
        assertTrue(sent[0].contains("10"), "body: ${sent[0]}")
    }

    @Test
    fun requestBuff_unknownBuffId_returnsFailure() = runTest {
        val (sender, _) = makeSenderCapturing()
        val mgr = BuffBotManager(chatSender = sender, database = BuffBotDatabase(emptyList()))

        val result = mgr.requestBuff(botName = "OakBot", buffId = 9999, turns = 5)

        assertTrue(result.isFailure)
        assertTrue(result.exceptionOrNull()?.message?.contains("9999") == true)
    }

    @Test
    fun requestBuff_success_returnsSuccess() = runTest {
        val (sender, _) = makeSenderCapturing()
        val db = BuffBotDatabase(listOf(
            BuffCost(buffId = 3004, buffName = "Empathy", meatCost = 100L, turns = 10)
        ))
        val result = BuffBotManager(sender, db).requestBuff("OakBot", 3004, 10)

        assertTrue(result.isSuccess)
    }
}
```

- [ ] **Step 2: Run test to confirm fails**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.buffbot.BuffBotManagerTest" --info
```
Expected: FAIL.

- [ ] **Step 3: Implement BuffCost**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/buffbot/BuffCost.kt
package net.sourceforge.kolmafia.buffbot

data class BuffCost(
    val buffId: Int,
    val buffName: String,
    val meatCost: Long,
    val turns: Int
)
```

- [ ] **Step 4: Implement BuffBotDatabase**

Data sourced from the desktop `BuffBotDatabase.java` and common buff bot pricing conventions.

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/buffbot/BuffBotDatabase.kt
package net.sourceforge.kolmafia.buffbot

class BuffBotDatabase(costs: List<BuffCost>) {

    private val costMap: Map<Int, BuffCost> = costs.associateBy { it.buffId }

    fun find(buffId: Int): BuffCost? = costMap[buffId]

    companion object {
        val default: BuffBotDatabase = BuffBotDatabase(listOf(
            BuffCost(buffId = 3004, buffName = "Empathy of the Newt",   meatCost = 100L, turns = 10),
            BuffCost(buffId = 3009, buffName = "Elemental Saucesphere",  meatCost = 100L, turns = 10),
            BuffCost(buffId = 1003, buffName = "Seal Clubbing Frenzy",   meatCost = 50L,  turns = 5),
            BuffCost(buffId = 1005, buffName = "Patience of the Tortoise",meatCost = 50L, turns = 5),
            BuffCost(buffId = 6014, buffName = "Fat Leon's Phat Loot Lyric", meatCost = 100L, turns = 10),
            BuffCost(buffId = 6003, buffName = "Ode to Booze",           meatCost = 100L, turns = 10)
        ))
    }
}
```

- [ ] **Step 5: Implement BuffBotManager**

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/buffbot/BuffBotManager.kt
package net.sourceforge.kolmafia.buffbot

import net.sourceforge.kolmafia.chat.ChatSender

class BuffBotManager(
    private val chatSender: ChatSender,
    private val database: BuffBotDatabase
) {
    suspend fun requestBuff(botName: String, buffId: Int, turns: Int): Result<Unit> {
        database.find(buffId)
            ?: return Result.failure(IllegalArgumentException("No known cost for buff $buffId"))
        return chatSender.sendPrivate(
            recipient = botName,
            message = "$buffId $turns"
        )
    }
}
```

- [ ] **Step 6: Run tests to confirm pass**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.buffbot.BuffBotManagerTest" --info
```
Expected: 3 tests PASS.

- [ ] **Step 7: Commit**

```bash
git add shared/src/commonMain/kotlin/net/sourceforge/kolmafia/buffbot/ \
        shared/src/commonTest/kotlin/net/sourceforge/kolmafia/buffbot/
git commit -m "feat(buffbot): BuffCost, BuffBotDatabase, BuffBotManager for sending buff requests"
```

---

## Task 12: Koin Wiring and Final Integration

**Files:**
- Modify: `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/di/SharedModule.kt`

Wire all Phase 4 singletons into the Koin module. Follow the existing `singleOf(::ClassName)` pattern where the class takes only injectable constructor params. For `BuffBotDatabase`, use `single { BuffBotDatabase.default }` since it doesn't take constructor params from Koin.

For `ChatPoller` — it needs a `CoroutineScope`. The pattern in this project for scope-needing classes is to pass the scope at call site (e.g., `SkillManager.initialize(scope)`). Since `ChatScreen` calls `chatPoller.start()` from a `DisposableEffect`, the poller just needs the `HttpClient` injected; the scope is obtained from `rememberCoroutineScope()` inside the screen.

**Revised ChatPoller Koin binding:** Since `ChatPoller` has a `scope` constructor param that can't come from Koin, use a `factory` that the screen creates via `remember { ChatPoller(get(), scope) }` — but that requires removing ChatPoller from Koin entirely and constructing it in the screen. **Simpler alternative:** remove the `scope` constructor param and have `ChatPoller` use an internal `CoroutineScope(SupervisorJob() + Dispatchers.Default)` that it owns. Update `ChatPoller` to own its own scope.

- [ ] **Step 1: Update ChatPoller to own its scope**

Open `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatPoller.kt`.

Replace the constructor and job management:

```kotlin
// shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatPoller.kt
package net.sourceforge.kolmafia.chat

import io.ktor.client.*
import io.ktor.client.request.*
import io.ktor.client.statement.*
import kotlinx.coroutines.*
import net.sourceforge.kolmafia.http.KOL_BASE_URL

class ChatPoller(private val httpClient: HttpClient) {

    var lastTime: String = "0"
        private set

    private val listeners = mutableListOf<(List<ChatMessage>) -> Unit>()
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.Default)
    private var pollingJob: Job? = null

    fun onMessages(listener: (List<ChatMessage>) -> Unit) {
        listeners += listener
    }

    suspend fun pollOnce() {
        try {
            val body = httpClient
                .get("$KOL_BASE_URL/newchatmessages.php") { parameter("lasttime", lastTime) }
                .bodyAsText()
            val response = ChatParser.parse(body)
            lastTime = response.lastTime
            if (response.messages.isNotEmpty()) {
                listeners.forEach { it(response.messages) }
            }
        } catch (_: Exception) {
            // Network errors are non-fatal; next poll will retry
        }
    }

    fun start() {
        if (pollingJob?.isActive == true) return
        pollingJob = scope.launch {
            while (isActive) {
                val body = runCatching {
                    httpClient.get("$KOL_BASE_URL/newchatmessages.php") {
                        parameter("lasttime", lastTime)
                    }.bodyAsText()
                }.getOrNull()
                if (body != null) {
                    val response = ChatParser.parse(body)
                    lastTime = response.lastTime
                    if (response.messages.isNotEmpty()) {
                        listeners.forEach { it(response.messages) }
                    }
                    delay(response.delayMillis)
                } else {
                    delay(3_000L)
                }
            }
        }
    }

    fun stop() {
        pollingJob?.cancel()
        pollingJob = null
    }
}
```

Also update `ChatPollerTest` to remove the `scope` parameter:
```kotlin
// In ChatPollerTest, change:
val poller = ChatPoller(httpClient = mockClient(json), scope = this)
// to:
val poller = ChatPoller(httpClient = mockClient(json))
```

Run tests to confirm still pass:
```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.chat.ChatPollerTest" --info
```

- [ ] **Step 2: Update ChatScreen to remove scope parameter from ChatPoller**

Open `ChatScreen.kt`. The `DisposableEffect` calls `chatPoller.start()` / `chatPoller.stop()` — no change needed there since `ChatPoller` now owns its scope. Remove any `scope` passing.

- [ ] **Step 3: Add all Phase 4 singletons to SharedModule**

Open `shared/src/commonMain/kotlin/net/sourceforge/kolmafia/di/SharedModule.kt` and add:

```kotlin
// Chat
singleOf(::net.sourceforge.kolmafia.chat.ChatManager)
singleOf(::net.sourceforge.kolmafia.chat.ChatSender)
singleOf(::net.sourceforge.kolmafia.chat.ChatPoller)

// Shop / coinmaster
singleOf(::net.sourceforge.kolmafia.shop.ShopRequest)
singleOf(::net.sourceforge.kolmafia.shop.CoinmasterRequest)

// Mall
singleOf(::net.sourceforge.kolmafia.mall.MallSearchRequest)
singleOf(::net.sourceforge.kolmafia.mall.MallPurchaseRequest)
single { net.sourceforge.kolmafia.mall.MallPriceManager() }

// Buff bot
single { net.sourceforge.kolmafia.buffbot.BuffBotDatabase.default }
singleOf(::net.sourceforge.kolmafia.buffbot.BuffBotManager)
```

Or use import statements at the top and shorter names — follow the existing style in `SharedModule.kt`.

- [ ] **Step 4: Run full Phase 4 test suite**

```
./gradlew :shared:jvmTest --tests "net.sourceforge.kolmafia.chat.*,net.sourceforge.kolmafia.shop.*,net.sourceforge.kolmafia.mall.*,net.sourceforge.kolmafia.buffbot.*" --info
```
Expected: all tests PASS. Count them in the output — every test class from Tasks 1–11 should appear.

- [ ] **Step 5: Build the full project**

```
./gradlew build
```
Expected: BUILD SUCCESSFUL.

- [ ] **Step 6: Commit**

```bash
git add shared/src/commonMain/kotlin/net/sourceforge/kolmafia/di/SharedModule.kt \
        shared/src/commonMain/kotlin/net/sourceforge/kolmafia/chat/ChatPoller.kt \
        shared/src/commonTest/kotlin/net/sourceforge/kolmafia/chat/ChatPollerTest.kt
git commit -m "feat(phase4): wire all Social & Economy modules into Koin; ChatPoller owns its scope"
```

- [ ] **Step 7: Tag Phase 4 deliverable**

```bash
git tag phase4-social-economy
```

---

## Self-Review Checklist

| Spec requirement | Task |
|---|---|
| Chat subsystem | Tasks 1–5 |
| Shops / coinmasters | Tasks 6–7, 10 |
| Mall browsing | Tasks 8–10 |
| Buff bot sending | Task 11 |
| Compose UI for all three areas | Tasks 5, 10 |
| In-memory price cache (MallPriceManager) | Task 9 |
| Coroutine polling (replaces Thread) | Task 2, 12 |
| `Result<T>` error model per spec | Tasks 3, 7, 8, 11 |
| Koin wiring for all new singletons | Task 12 |
| New tabs in App.kt navigation | Tasks 5, 10 |
