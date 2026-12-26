# Chrome Browser

## 2026-05-15

- Google Search - "AI Mode"
- Search Keyword:
  > chrome vertical tabs

Google Chrome officially supports native vertical tabs, allowing you to move your tab bar from the top to the left side of your browser window. Because this productivity update is still rolling out gradually, you may need to force-enable it using an experimental flag. [1, 2, 3, 4]

## How to Enable Native Vertical Tabs

Follow these steps to unlock and use the native sidebar interface:

* Open Flags: Type `chrome://flags` in your address bar and press Enter.
* Search Flag: Type vertical tabs into the search bar at the top of the page.
* Enable Feature: Change the drop-down menu next to Vertical Tabs from "Default" to Enabled.
* Relaunch Browser: Click the Relaunch button in the bottom right corner to restart Chrome.
* Switch the Layout: Right-click an empty space on your top tab bar and select Show Tabs Vertically (or Move tabs to side). [2, 3, 5, 6, 7] 

Note: You can instantly switch back at any time by right-clicking the sidebar and selecting Show Tabs Horizontally. [8, 9, 10] 

## Core Native Features

The built-in system is designed to handle high tab volumes seamlessly: [11, 12, 13, 14] 

* Collapsible Sidebar: Click the three-line menu icon to collapse the bar into a compact icon-only strip, maximizing your webpage viewing area.
* Drag-and-Drop: Click, hold, and slide tabs vertically to easily reorder your workspace.
* Full Group Integration: Tab groups persist naturally in the vertical stack, helping organize long-term multi-page projects. [1, 2, 12, 15, 16] 


## Alternative Extension Workarounds

If you prefer advanced custom layouts, a side-by-side view, or want to position your tabs on the right side of the screen, you can use specialized tools from the Chrome Web Store: [17, 18] 

| Tool Name [18, 19, 20, 21, 22] | Key Functionality | Unique Benefit |
|---|---|---|
| Vertical Tabs by Publisher[](https://chromewebstore.google.com/detail/vertical-tabs/efobhjmgoddhfdhaflheioeagkcknoji?hl=Zh-TW) | Moves tab organization directly into Chrome's official Side Panel system. | Supports seamless automatic theme synchronization (Dark/Light mode). |
| Vertical Tabs in Side Panel[](https://chromewebstore.google.com/detail/vertical-tabs-in-side-pan/akahnknmcbmgodngfjcflnaljdbhnlfo) | Provides dedicated scroll, list, and bottom-bar search utilities. | Features fast actions like double-clicking anywhere on a tab row to close it. |
| SideTab Pro[](https://chromewebstore.google.com/detail/sidetab-pro-vertical-tabs/fehfojhhnbfbclgpffmffigfgngbpnmj) | Combines running tabs, browser bookmarks, and your reading list. | Includes automated productivity scripts like domain auto-grouping and duplicate removal. |

Would you like help mapping out keyboard shortcuts to manage these tabs faster, or are you looking to troubleshoot issues with a specific Chrome version?

[1] [https://www.reddit.com](https://www.reddit.com/r/browsers/comments/1s0lbzq/vertical_tabs_have_finally_arrived_in_the_stable/)
[2] [https://www.youtube.com](https://www.youtube.com/watch?v=UzHZTgjOr3M)
[3] [https://www.youtube.com](https://www.youtube.com/watch?v=38afwHxqCPc)
[4] [https://mashable.com](https://mashable.com/article/google-chrome-vertical-tabs)
[5] [https://www.youtube.com](https://www.youtube.com/watch?v=PqUKej3ucQ0)
[6] [https://www.reddit.com](https://www.reddit.com/r/chrome/comments/1sf4lqp/with_vertical_tabs_youll_now_have_the_option_to/)
[7] [https://www.reddit.com](https://www.reddit.com/r/browsers/comments/1qcr3fe/this_is_what_chrome_vertical_tabs_look_like/)
[8] [https://support.google.com](https://support.google.com/chrome/answer/2391819?hl=en&co=GENIE.Platform%3DDesktop)
[9] [https://ca.news.yahoo.com](https://ca.news.yahoo.com/hate-tiny-chrome-tabs-don-063308575.html)
[10] [https://pureinfotech.com](https://pureinfotech.com/enable-vertical-tabs-chrome/)
[11] [https://www.reddit.com](https://www.reddit.com/r/chrome/comments/1rn12gc/vertical_tabs_in_chrome_just_saw_this_demo_and_it/)
[12] [https://www.xda-developers.com](https://www.xda-developers.com/chrome-vertical-tabs-changed-how-i-use-browser/)
[13] [https://ca.news.yahoo.com](https://ca.news.yahoo.com/hate-tiny-chrome-tabs-don-063308575.html)
[14] [https://www.bookmarkify.io](https://www.bookmarkify.io/blog/chrome-tab-organizer)
[15] [https://www.youtube.com](https://www.youtube.com/watch?v=eK-O0mUEPGM)
[16] [https://www.reddit.com](https://www.reddit.com/r/MicrosoftEdge/comments/1b240mx/do_you_use_vertical_tabs_why/)
[17] [https://chromewebstore.google.com](https://chromewebstore.google.com/detail/vertical-tabs/efobhjmgoddhfdhaflheioeagkcknoji)
[18] [https://chromewebstore.google.com](https://chromewebstore.google.com/detail/vertical-tabs/efobhjmgoddhfdhaflheioeagkcknoji?hl=Zh-TW)
[19] [https://chromewebstore.google.com](https://chromewebstore.google.com/detail/vertical-tabs-in-side-pan/akahnknmcbmgodngfjcflnaljdbhnlfo)
[20] [https://chromewebstore.google.com](https://chromewebstore.google.com/detail/sidetab-pro-vertical-tabs/fehfojhhnbfbclgpffmffigfgngbpnmj)
[21] [https://chromewebstore.google.com](https://chromewebstore.google.com/detail/vertical-tabs-in-side-pan/akahnknmcbmgodngfjcflnaljdbhnlfo)
[22] [https://www.reddit.com](https://www.reddit.com/r/chrome_extensions/comments/61rfck/what_is_your_favourite_new_tab_note_extension/)

## 2026-12-25

- 把 Google AI Search 設成「搜尋捷徑」：

  ```text
  {google:baseURL}search?q=%s&udm=50
  ```

- 把免費仔 ChatGPT 設成「搜尋捷徑」：

```text
  https://chatgpt.com/search?q=%s
  ```

- 以前也會用類似的做法來快速查 Jira Ticket

  ```text
  https://issues.apache.org/jira/browse/KAFKA-%s
  ```
