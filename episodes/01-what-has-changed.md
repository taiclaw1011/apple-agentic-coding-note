# 跟 agent 寫程式，什麼變了？Apple〈Agentic coding practice〉第一集文字版

> Apple Developer 的系列影片〈Agentic coding practice〉第一集〈What has changed?〉，由主持人 Angelica 和參與打造 Xcode agentic coding 體驗的 Nathan Lawrence 對談，約 22 分鐘，英文。這篇是它的繁中文字版，整理成三課：
>
> 1. 輕手還是重手：什麼時候該強力引導 agent
> 2. 跟上 agent 的速度：該看什麼、可以略過什麼
> 3. 可組合的 Xcode：四種接點，以及反過來接 Xcode
>
> 不看影片也讀得懂。想用聽的，可以看我做的中文講解影片（約 9 分鐘）：https://youtu.be/oCwIOZVnzps 。Apple 原影片：[What has changed? | Agentic coding practice (Episode 1)](https://developer.apple.com/videos/play/tech-talks/111470/)。

## 先說清楚：怎麼分辨哪些是 Apple 說的

這篇文章混了四種內容，我用下面的方式分開：

- **一般段落**：轉述 Apple 影片的內容（原影片連結在文章開頭和文末）。引號裡的英文是影片原話的短引。
- **【Apple 文件補充】**：影片沒講、出自 developer.apple.com 文件的細節，附文件連結（2026-12-17 查閱）。
- **【我的整理】／【我的解讀】／【我的延伸】**：我自己的歸納、推論或延伸，**不是 Apple 的說法**。
- **【通用例子】**：我自己編的 iOS 開發例子，影片和文件裡都沒有。

後三種一律放在引用框裡，並在開頭標出種類。

---

## 開場：寫程式的成本降低之後

Nathan 在 Apple 擔任工程經理（engineering manager），所屬的 Developer Intelligence Foundations 團隊負責把大型語言模型、agentic coding 整合進開發者工具；他之前做過 Xcode 的原始碼編輯器，也短暫管理過那個團隊。

主持人先問：coding agent 對 app 開發的影響是什麼？Nathan 的回答是，當「寫程式本身」的成本開始下降，會帶來一個很重大的改變。把程式碼放上頁面、讓它編譯過，原本要花大量時間和心力；這個成本降低之後，你可以把視角拉高、專注在想法上。他說這也讓人更敢挑戰有野心的目標，並能在比以前大得多的規模上排解問題。

---

## 第 1 課｜輕手還是重手：什麼時候該強力引導 agent

> 影片版這一段：https://youtu.be/oCwIOZVnzps

### 蛇行開發路徑

Nathan 描述了一個很多人都會掉進去的情況，他稱為**蛇行開發路徑**（serpentine development path）：你用一種方式下 prompt，接著發現其實不想要那樣，改成加另一個功能。這種來回可以大到整個功能換掉，也可以小到「按鈕往左一點；不對，太左了；往右一點；又太右了」。

他說這很常見，通常出在兩個地方：人沒有把意圖表達得夠精確，或者工具做了你沒預期的事。接著他講到 agent 怎麼會走到你沒預期的地方（這個框架和下面的分步是我排的）：

1. agent 的工作，是把文字轉成意義（encode meaning from text），這正是 LLM 擅長的事。
2. 你看到的只是這段意義的一個面向；但沒有理由認為，它對 agent 不會隱含其他面向。就跟人與人之間一樣，你不一定看得出事情往哪裡走。
3. 所以 agent 可能「對你有一些你還不了解的計畫」。隨著時間一點一點累積，它可能自己走向一個完全不同的方向。如果你不追蹤正在發生什麼、為什麼發生，並確保你做的每一個決定都相對是**有意識的**（intentional），它就會自己走偏。

> **【通用例子】**
> 你請 agent「把設定頁做得現代一點」。它把 `UITableView` 換成 SwiftUI 的 `List`，順手把深色模式的顏色也改了。你只注意到列表變好看，沒發現顏色被動過；下一輪你請它「統一字體大小」，它又以剛剛改過的顏色為基礎繼續調整。幾輪之後，設定頁和 app 其他畫面的風格已經對不起來，而你說不出是哪一輪開始偏的。

### 幻覺就是功能：能輕手就輕手

那是不是每次都該把 prompt 寫得極度詳盡、寫成好幾段？主持人直接這樣問。Nathan 從幻覺講起：

- 我們以前常說，LLM 有**幻覺**（hallucination）這個大問題，它們會自己推論、編出東西。這沒錯。如果沒有檢查自己的成果，它們分不出客觀事實和自己編的內容。
- 但同一種「從舊資訊合成新資訊」的能力，正是魔法發生的地方。他的原話是「that's the feature」：它能自己建立新的抽象系統、想通概念。

他說這是同一枚硬幣的兩面，所以結論是：只要有可能，就用**輕手**（light hand）使用這些工具，換取魔法和彈性；只有在你確定需要的時候，才**強力引導**（guiding them strongly），讓它保持在軌道上。用力過頭的話，你得不到那種魔法般的體驗，只會得到「a really oblique way of writing code」，一種非常迂迴的寫程式方式。

主持人接著補充：這樣看來，蛇行開發路徑其實非常有用，因為它留了空間讓 agent 給你驚喜，甚至提醒你功能計畫裡該加什麼。Nathan 同意，他把這種驚喜比作腦力激盪時被同事的點子嚇一跳，認為這是這類工具很有價值的一部分，不想失去它。

> **【我的解讀】蛇行到底是好是壞？**
> 前面 Nathan 講蛇行，緊接著講 agent 會自己走偏；這裡主持人又說蛇行留下驚喜的空間，兩段話怎麼接起來？我注意到，Nathan 用的字是 intentional（有意識的），主持人問的卻是 explicit（寫得極度詳盡）。
> - 壞的蛇行：方向一點一點偏掉，而你沒發現。
> - 好的蛇行：agent 提出你沒想到的方向，你看見了，並且決定走過去。
>
> 兩者的 prompt 可能一樣長，差別在每一次轉彎是不是你選的。這是我把兩段話對起來的方式，Nathan 沒有這樣明說。

### 什麼時候算「確定需要」？

> **【我的整理】三個條件是我自己的歸納，影片沒有提出**
> Nathan 只說「確定需要時」才用重手，沒有說怎麼判斷。下面三個條件是我自己的判斷法：第 1 條呼應這一集後面的一段話，第 2、3 條在影片裡沒有依據。三個都不符合，就先用輕手。
>
> 1. **碰到外部世界**：做了就收不回，而且會影響別人。這一條呼應第 2 課 Nathan 說要盯緊的「碰到外部世界的 tool call」。
> 2. **已知會走偏**：這個坑已經踩過一次，你確定它會再踩，所以要把它拉回軌道。
> 3. **答案已經決定**：這裡沒有讓它發揮的空間，讓它猜只會換來一輪蛇行。

> **【通用例子】**
>
> | 條件 | iOS 開發裡的例子 |
> |---|---|
> | 碰到外部世界 | `git push`、開 PR 或在 PR 上留言、上傳 build 到 TestFlight、修改 App Store Connect 的資料、清掉模擬器或裝置上的資料 |
> | 已知會走偏 | 專案最低支援 iOS 17，agent 卻一再寫出 `NavigationView`、`ObservableObject` 這類舊寫法；或新增檔案時一再忘記加進正確的 target |
> | 答案已經決定 | 按鈕文字、本地化字串的 key 命名規則已經定案；品牌色已經定義在 Asset Catalog 裡，不該自己挑色碼 |
> | 三個都不符合（用輕手） | 新畫面的版面怎麼排、一個大型重構要怎麼切、一個 bug 有哪些可能的原因 |

### 清理工作檯

同時，Nathan 也提醒要留意 agent 所處的環境。他的推理是這樣的（順序是我排的）：

1. 這些工具看得到正在發生的一切；而寫程式時，很容易留下已經不再相關、不再適用的程式碼。
2. agent 會一路往前完成任務，因為它就是被設計成完成任務的機器（task completion machine），不會去注意旁邊每一件奇怪的事。
3. 所以身為人在迴圈裡（human in the loop）的那個人，你的工作常常是稍微**清理一下工作檯**（clearing the work surface off a little），讓 agent 在一個乾淨的環境裡完成任務。

主持人補了一句：它們是速度非常快的完成任務機器，所以確保它擁有需要的一切、而且沒有多餘的東西，對整個過程很有幫助。Nathan 回應，這具體要怎麼做會變化很多，他說之後應該還會多談；但核心是把問題框對。他說「怎麼框住問題、怎麼給 agent 做好工作需要的脈絡」，正在變成人類使用這些工具時最大的課題。

> **【我的整理】清理工作檯的做法**
> 下面是我自己的做法，影片沒有提到：
> - 一個 session 只做一件事，做完再開新的。
> - 已經用不到的舊檔案直接刪掉，不要只在 prompt 裡叫它「忽略那些檔案」。檔案還在，它就搜尋得到；叫它忽略的那句話本身，也佔了工作檯的空間。
> - 重手的規則其實也放在工作檯上。專案的規則檔（例如 `AGENTS.md`、`CLAUDE.md`）通常每個任務都會被讀進去，不管這個任務用不用得到。一條三個條件都不符合的規則，每一次都會佔掉一點注意力。

> **【通用例子】**
> 你把個人資料頁從 UIKit 搬到 SwiftUI，新的 `ProfileView` 已經上線，但舊的 `ProfileViewController` 和它的 `.xib` 還留在專案裡。之後你請 agent「在個人資料頁加一個頭像編輯按鈕」，它搜尋到兩個看起來都像個人資料頁的地方，可能改錯檔案，或兩邊都改。把舊檔案刪掉，比在每個 prompt 裡提醒它「不要動舊的」可靠。

---

## 第 2 課｜跟上 agent 的速度：該看什麼、可以略過什麼

> 影片版這一段：https://youtu.be/oCwIOZVnzps

主持人提到，很多開發者在這種新的工作方式裡遇到的困難，是很難跟上 agent 的速度，也很難一路理解它到底在做什麼。Nathan 說，這個問題有幾種不同的形式。

### 第一種：往廣的方向擴張

1. 你往**廣度**（horizontally）擴張，而不是往深度看：同時開了很多工作，讓它們各自狂奔。
2. 大量的程式碼改動不斷湧回來，審查變得難以負荷，你搞不清楚專案現在處於什麼狀態，甚至不知道哪一個分支才是真的。
3. 遇到這種情況，就是檢視自己做法的機會，看看能不能把操作的方式收窄、聚焦。

他觀察到：當你聚焦、工具也運作得很好時，agent 產生的「可審查的改動量」往往跟你審查人類同事的程式碼時預期的改動量差不多。超出這個範圍，就很難確定到底發生了什麼事。

> **【通用例子】**
> 「把整個 app 從 UIKit 換成 SwiftUI」一次交回來，可能是上百個檔案的改動，沒有人審得完。換成「先把設定頁換成 SwiftUI，其他畫面不動」，改動量就接近同事一次 PR 的大小，你看得出它改了什麼、有沒有改壞東西。

### 第二種：transcript 滾得比你讀得快

就算你只盯著一個 agent，往下看 transcript（agent 工作過程的對話紀錄）想搞懂每一件事，也會遇到困難。它會一邊自言自語，一邊開檔、關檔、到處檢查，例如能不能編譯。Nathan 說，那些語言不一定是我們熟悉的英文；它們在自言自語、喃喃不休，大意是它們並不是被最佳化成用人類的方式講話。那時候它們是在跟自己說話，不是在跟你說話。

他的建議是：

- 讓它說，不必每句都看：他認為讓這些話發生一點是有價值的，你可以看一眼，然後判斷「this chatter is not for me」。思考區塊（thinking block）尤其如此：看看很有趣，也有用，因為你知道 agent 正在盤算什麼；但即使在思考區塊之外，agent 在一個回合中邊改檔邊自言自語的內容，通常也可以不理會。
- 真正要注意的，是碰到外部世界的 tool call：你不會希望 agent 跑去做你不同意的事。
- 要注意最終成果，也就是原始碼本身：Nathan 說，到目前為止，還沒找到任何東西，比「plain old source code」更能清楚地向人表達一段程式會怎麼運作的確定意圖；我們至今還在用原始碼工作，是有原因的。

> **【我的整理】把 transcript 分成三類**
> 我把上面的建議整理成三類，方便邊看邊分流。分類名稱和每類的例子是我加的：
>
> | 分類 | 包括什麼 | 怎麼處理 |
> |---|---|---|
> | 過程 | 自言自語、思考區塊、讀檔、搜尋、「編譯過了沒」的來回 | 可以略過 |
> | 外部動作 | push、PR 留言、刪資料、動到別人的環境 | 要盯緊 |
> | 程式變更 | 每一次改檔的內容、最後的 diff | 要細讀 |
>
> 生活版的比喻：請師傅來家裡修水管。他一邊做一邊碎碎念，你不用每句都聽；他要關總水閥、要打牆的時候，你一定要在場；最後你要親眼看接好的管子，而不是只聽他說「好了」。

> **【通用例子】一段虛構的 transcript 怎麼分流**
>
> | transcript 裡的一行 | 分類 |
> |---|---|
> | 「讓我先看看 `CartViewModel.swift` 的結構……」 | 過程 |
> | 搜尋專案裡所有用到 `CartItem` 的地方 | 過程 |
> | 建置失敗，缺一個 `import`，補上後重新建置 | 過程 |
> | `git push origin feature/cart-badge` | 外部動作 |
> | `xcrun simctl erase all`（清除所有模擬器） | 外部動作 |
> | `CartViewModel.swift` 的改動：購物車數量改成用 `@Observable` 追蹤 | 程式變更 |

> **【Apple 文件補充】在 Xcode 裡控制 agent 能用的指令和工具**
> 想更細地控制 agent 執行任務時使用的指令和工具，可以在 Intelligence 設定的 Permissions 裡管理：在 Allowed Commands 加入或移除允許 agent 使用的命令列工具，在 Allowed Tools 移除先前允許過的工具。（[Extending and customizing agents](https://developer.apple.com/documentation/xcode/extending-and-customizing-agents)）
>
> **【我的延伸】** 這是讓「盯緊外部動作」不必全靠人眼的一種方式：只把不碰外部世界的命令列工具（例如只讀取資訊的指令）加進允許清單，會碰到外部世界的動作就不要預先允許。

### 看不懂就問，看到錯就直接改

主持人提到，很多人可能會被 agent 產生的程式碼嚇到，尤其是用到自己不熟的框架或 API 的時候，即使是有經驗的開發者也一樣。Nathan 先聲明，他的建議不一定是所有人的建議，不同的人對怎麼使用這些工具會有不同看法。接著他講了三件事：

1. 對他來說，有一個原則很重要：確保你的意圖有透過原始碼表達出來，並持續注意裡面寫了什麼，因為你要為那份原始碼負責。
2. 這些 agent 懂的系統和原理遠比任何個人多，因為它們用大量資料訓練。他舉自己為例：他不是程式設計師兼專家級物理學家兼芭蕾舞者，所以不管你多資深，都會碰到新東西。
3. 但你手上有一個可以對話的工具：可以請它用簡單的英文解釋它做了什麼、幫你畫圖、做小小的說明頁，或到文件裡查資料、幫你找出最重要的文件。他提到 Xcode 本身就有很好的文件搜尋工具。

主持人接著說，Xcode 的設計本來就有助於跟程式碼保持連結：對話和原始碼編輯器並排、從 transcript 點一下就能進到程式碼、在旁邊顯示 diff。Nathan 補充，很多人沒發現這個介面有多彈性、多**可組合**（composable）：可以用 Xcode 一般的導覽快捷鍵把對話移到任何位置，放在原始碼旁邊，或佔滿整個寬度。全寬檢視的好處是，agent 改程式時，即時的原始碼檔案會在改動旁邊跳出來。

他說，有時候你看著那些改動，會發現一個明顯的問題。你可以跟 agent 爭論半天該怎麼改，但問題就在眼前；而因為這是 Xcode，那是一般原始碼編輯器裡完全可編輯的程式碼，你可以直接動手修。

> **【Apple 文件補充】artifacts pane 和 change bars**
> 文件說明，agent 對專案檔案做的改動會出現在 transcript 右邊或下方的 **artifacts pane**（成品窗格）；每個新增或修改的檔案都有比較檢視或預覽，並用多色的 **change bars**（變更標記）標出改動。你也可以在某個檔案或某一行加上註記（annotation），Xcode 會把這段 prompt 連同檔名和行號加進訊息欄，按送出後交給 agent。（[Writing code with intelligence in Xcode](https://developer.apple.com/documentation/xcode/writing-code-with-intelligence-in-xcode)）

> **【通用例子】**
> agent 幫你加了一段 `AsyncStream`，你不熟它的生命週期。可以這樣問：「用白話解釋這個 stream 什麼時候結束、誰負責取消；畫一張時序圖；再幫我找 Apple 文件裡最相關的一頁。」如果你一眼看出它把 `[weak self]` 漏掉了，就直接在編輯器裡補上，不必再寫一段 prompt 說服它。

### Git：安全網，也是決策資料庫

主持人問，要收尾之前，還有什麼能優化這個流程？Nathan 說，這點對很多開發者來說不用講也知道，但他還是要非常明確地提出來：有很多獨立開發者可能是第一次在 Apple 平台上開發；用 Apple 的工具，不碰任何**版本控制**（version control）也能走很遠。最普遍、也是 Xcode 原生整合的，是 Git。他的原話是：如果要在這些環境裡跟 coding agent 一起工作，「you need Git」。

版本控制的好處有兩層，第一層是 Nathan 講的，第二層是主持人補的：

- 對你：專案裡的改動又多又雜，很難追蹤；尤其當你擴大規模，同時跟多個 agent 或人類同事一起工作時，版本歷史非常重要，還能在你發現做錯選擇時回復到之前的版本。他說這帶來一種其他方式給不了的安全感，所以他們把版本控制看作讓 agent 好用的基本條件之一。
- 對 agent：主持人補充，agent 其實可以把這份歷史當成「a database of decisions」，一個**決策資料庫**；讓你看懂改動的那條路，也會幫助 agent 做決策。Nathan 同意，他說看著 agent 翻閱版本控制的歷史、理解專案過去的狀況和哪裡出過錯、確保不再犯同樣的錯，是很神奇的事。

> **【Apple 文件補充】History 滑桿需要 Git**
> 在 Xcode 的 coding assistant 裡，可以從 History 看到依時間排列的 prompt 清單，旁邊有一個滑桿；往上移會撤銷改動，往下移會加回下一個 prompt 的改動，按 Restore 就把專案檔案更新到滑桿的狀態。文件特別註明：要使用 History，專案必須有 Git repository。（[Writing code with intelligence in Xcode](https://developer.apple.com/documentation/xcode/writing-code-with-intelligence-in-xcode)）

> **【我的延伸】commit message 要寫「為什麼」**
> 如果歷史是 agent 的決策資料庫，commit message 就不只寫給人看，也寫給下一個 agent 看。只寫「修正版面」，它讀不到理由；寫成「iPad 分割畫面時改用 view 的尺寸計算版面，不再用 `UIScreen.main.bounds`，因為後者拿到的是整個螢幕」，下次它碰到這段程式碼，就知道為什麼不能改回去。這是我的推論，影片沒有談 commit message。

---

## 第 3 課｜可組合的 Xcode：四種接點，以及反過來接 Xcode

> 影片版這一段：https://youtu.be/oCwIOZVnzps

### Apple 的立場：不規定唯一的用法

主持人問：Xcode 的 agentic 工作流程設計得很有彈性，可以裝 plug-in、選自己想用的供應商，甚至用本機模型，為什麼要這樣設計？

Nathan 說，他們把 agentic 功能帶進 Apple 的開發者技術時，很重視一件事：「did not prescribe just one way」，不規定只有一種使用方式，因為大家想用的工具和技巧各不相同。所以他們做了一個非常可組合的系統：你可以帶進 agent plug-in、MCP server、自己的 skill，甚至自己的 ACP agent，用起來就像 Xcode 原生的一部分。

### 四種接點，各管什麼

影片只列出名字，沒有解釋。下面的說明來自 Apple 文件：

> **【Apple 文件補充】四種接點**
>
> **Skill**：Xcode 內建了一些專業知識（expertise），能引導 agent 在高層次任務上使用最好的 API 和流程，並會依你的 prompt 自動套用。例如 prompt 裡要求翻譯 app 的某個部分時，Xcode 會執行在地化步驟並使用翻譯用的 subagent；要求規劃時，會自動進入不修改程式碼的 plan mode。想確定 agent 用某個 skill，可以在訊息欄輸入 `/`，例如選 `plan` 開始規劃、`exit-plan` 結束。也可以用設定檔建立自己的 skill。
>
> **MCP server**：MCP 是 Model Context Protocol。可以在 agent 專屬的設定檔裡加入額外的 MCP server。Xcode 自己也提供一個 MCP server，讓外部 agent 使用 Xcode 的能力（見下一節）。
>
> **Plug-in**：可以安裝 plug-in，裡面包含額外的 subagent、MCP server 和 skill。在 Intelligence 設定的 Plug-ins 管理，可以從 URL 等方式匯入，最後選擇要安裝哪些元件。
>
> **ACP agent**：ACP 是 Agent Client Protocol。沒有出現在 Intelligence 設定裡、但支援 ACP 的 agent，可以用 Agents 底下的 Add an Agent 加進來。
>
> 出處：[Extending and customizing agents](https://developer.apple.com/documentation/xcode/extending-and-customizing-agents)、[Giving external agents access to Xcode](https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode)、[Setting up coding intelligence](https://developer.apple.com/documentation/xcode/setting-up-coding-intelligence)
>
> 其他相關細節：
> - Xcode 內建的 skill 可以用 `xcrun agent skills export` 匯出；想多了解某個 skill，可以請 agent 描述它，或給你使用它的範例 prompt。
> - 自訂設定檔放在 `~/Library/Developer/Xcode/CodingAssistant` 底下的 agent 專屬資料夾，例如 Claude Agent 的 `ClaudeAgentConfig`、Codex 的 `codex`。文件註明，這些設定「only affect agents when you launch them in Xcode」，只影響在 Xcode 裡啟動的 agent。
> - 和「本機」有關的設定，我在文件裡找到的是 Chat 區塊的 Add a Chat Provider：可以選 Locally Hosted（跑在你 Mac 上的供應商），供應商必須支援 Chat Completions API。這是不是就是主持人說的「本機模型」，文件沒有明說。（[Setting up coding intelligence](https://developer.apple.com/documentation/xcode/setting-up-coding-intelligence)）

> **【我的整理】一句話記法**
> skill 是方法，MCP 是手，plug-in 是包裹，ACP 是換一個人。

> **【通用例子】**
>
> | 需求 | 接在哪裡 |
> |---|---|
> | 團隊新增本地化字串有固定步驟（key 命名、補齊各語系、跑檢查） | skill |
> | 想讓 agent 讀 issue tracker 上的 ticket，或讀設計稿的尺寸 | MCP server |
> | 新同事到職，要一次裝好團隊的 skill 和 MCP 設定 | plug-in |
> | 想在 Xcode 裡改用另一家、支援 ACP 的 agent | ACP agent |
>
> plug-in 那一列要注意：Apple 文件只說明怎麼安裝 plug-in，沒有說明怎麼製作或打包。

### 反過來接 Xcode

對談中接著提到，Xcode 有很多存在超過十年、對開發很有用的工具，現在 agent 都能使用；而只要在 Xcode 設定裡打開 MCP server 的開關，不管從什麼介面使用 agent，都能用到同樣的工具。

> **【Apple 文件補充】讓外部 agent 使用 Xcode**
> 文件說明，從 Xcode 外面啟動的 agent（外部 agent），經過你的允許，可以修改 Xcode 專案、執行建置之類的動作。步驟大致是：
> 1. 在 Xcode > Settings > Intelligence 的 Model Context Protocol 底下，把「Allow External Agents to Use Xcode Tools」設成 Always 或「While Xcode is Open」。
> 2. 在終端機用 `xcrun mcpbridge` 設定外部 agent。以 Claude Code 為例：`claude mcp add --transport stdio xcode -- xcrun mcpbridge`；Codex 則是 `codex mcp add xcode -- xcrun mcpbridge`。
> 3. 開始對外部 agent 下 prompt 之前，先在 Xcode 裡打開你的專案。外部 agent 連上 Xcode、以及正在使用時，Xcode 會提示你。
>
> 文件也提到，可以視需要把關於 Xcode 和專案的提示，寫進外部 agent 使用的設定檔，例如 `AGENTS.md` 或 `CLAUDE.md`。（[Giving external agents access to Xcode](https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode)）

> **【我的整理】兩條路的差別**
> 在 Xcode 裡用內建的 agent，和在終端機裡用外部 agent 接 Xcode，都能用到 Xcode 的能力。外部 agent 那一邊能設定哪些東西（skill、權限、規則檔等），取決於那個 agent 本身，Apple 文件沒有說明。我覺得最明顯的差別在介面：Xcode 內建的 agent，旁邊就是即時的程式碼和 artifacts pane，還有 History 滑桿可以照 prompt 回復。
>
> 要留意的是上一節那條文件註記：`CodingAssistant` 資料夾裡的設定只影響在 Xcode 裡啟動的 agent。所以在兩條路之間切換之前，先確認你的規則和 skill 跟不跟得過去。我讀過的文件沒有說明 Xcode 內建的 agent 會不會讀你在 Xcode 外的設定，這一點要自己試。

### 少人監督的設定，以及流程本身也是你設計的

Nathan（從上下文判斷，字幕沒有標講者）說這個 MCP 功能很了不起，理由有幾個：在任何使用 agent 的場合，你都可以打開一個專案，馬上開始實驗 Apple 平台的開發；如果想做大規模的事，把很多 agent 分派到很多台電腦上，也可以用這個 MCP 功能做出很強大、較少人監督（less-supervised）的設定，完全不需要操作 Xcode 的介面。他說之後的集數會再詳細談。

主持人接著說，coding agent 改變的不只是你能做出什麼功能、app 的品質，也改變了開發流程本身可以怎麼設計；這些都由團隊或開發者自己決定。

> **【我的解讀】「分派很多 agent」跟第 2 課的「聚焦、別往廣擴張」衝突嗎？**
> 影片沒有直接回答。我的解讀是：差別在誰把關。
> - 第 2 課的情境，是你自己審每一份改動，所以廣度一超過你審得完的量就會失控。
> - 少人監督的設定，是把一部分把關交給機器。前提是第 1 課的重手要做足：外部動作有規則擋住，已知的坑有自動檢查，測試會說實話。
>
> 兩者不衝突，但後者的門檻比較高。Nathan 說之後的集數會更詳細地談，到時候再驗證這個解讀。

---

## 三課濃縮成三句話

> **【我的整理】**
> 1. 能輕手就輕手；重手只留給碰到外部世界、已知會走偏、答案已經決定的地方。
> 2. 過程可以略過，外部動作要盯緊，程式變更要細讀。
> 3. 每一個需求，先問它該接在哪裡：skill、MCP、plug-in，還是 ACP。
>
> 一個小作業：打開你專案的規則檔（例如 `AGENTS.md` 或 `CLAUDE.md`），找一條寫得有道理的規則，再找一條可能重手過頭的。

影片最後，主持人預告 Nathan 之後還會回來，談幫助 agent 更順利完成任務的技巧，以及 Xcode 內建了哪些支援；下一集則會和設計團隊的 Sam 聊 agent 怎麼支援原型製作。

---

## 參考來源

- Apple Developer 影片：[What has changed? | Agentic coding practice (Episode 1)](https://developer.apple.com/videos/play/tech-talks/111470/)
- Apple 文件（2026-12-17 查閱）：
  - [Extending and customizing agents](https://developer.apple.com/documentation/xcode/extending-and-customizing-agents)
  - [Setting up coding intelligence](https://developer.apple.com/documentation/xcode/setting-up-coding-intelligence)
  - [Giving external agents access to Xcode](https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode)
  - [Writing code with intelligence in Xcode](https://developer.apple.com/documentation/xcode/writing-code-with-intelligence-in-xcode)
- 我的中文講解影片：https://youtu.be/oCwIOZVnzps

---

*聲明：本文為個人學習筆記，與 Apple 無關聯。文中轉述與短引的影片和文件內容，版權屬於 Apple；標示為「我的整理」「我的解讀」「我的延伸」「通用例子」的部分是作者自己的內容，不代表 Apple 的說法。*
