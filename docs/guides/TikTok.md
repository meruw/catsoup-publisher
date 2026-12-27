---
layout: guide
order: 11
section: Services
title: TikTok
permalink: /guides/tiktok/
---
# Connect a TikTok account

There are three ways to post on TikTok. All of them need a TikTok developer app and your accounts connected in Publisher.

| Mode | How it works |
| --- | --- |
| **Inbox** | Publisher sends the video and you finish the post in the TikTok app |
| **Browser** | Publisher fills in the post in TikTok Studio, in Google Chrome, and you click **Publish** |
| **Direct Post** | You publish from Publisher. It needs an extra permission from TikTok |

## Set up the developer app

1. In [TikTok for Developers](https://developers.tiktok.com/), add **Login Kit** for Desktop and the **Content Posting API**.
2. Register `http://127.0.0.1:*/callback/` and request `user.info.basic` and `video.upload`.
3. If you use a sandbox, add both accounts as target users.
4. In Publisher, open **Settings → Developer credentials → Manage credentials → TikTok** and paste the **Client key** and **Client secret** from that same app or sandbox. They work for both languages.

## Connect each language

Select **Accounts → ES → TikTok → Connect → Sign in with TikTok**. TikTok may use the account that's already open in your browser, so check the @username before you accept. Use **Change account** if it's the wrong one. Repeat under **EN**.

## Send to the inbox

1. Review the video, edit its **TikTok** post and choose **Approve post**.
2. Choose the send button above the editor, check the account and select **Send to TikTok inbox**.
3. Open the notification in the TikTok app with that account, paste your caption and publish. TikTok doesn't accept captions or covers for inbox videos, so copy the text to your phone.

While Publisher is open, it checks if TikTok received the video and if you finished the post. Open **Posts**, the video and the TikTok account to see the latest status. The notification can take a while. Don't send the video again just because it's late.

## Post from the browser

1. In **Accounts**, select **ES** or **EN** and expand **Set up browser session** under TikTok. Enter the exact `@username` and choose **Open TikTok browser**.
2. Sign in in that window and choose **Verify account** in Publisher. Repeat for the other language. These windows are separate from your everyday Chrome.
3. Save and approve the post, then choose **Send to TikTok → Browser → Prepare in TikTok**. The caption can have up to 2,200 characters.
4. When the form is ready, check who can watch it and any content disclosures, and click **Publish** in TikTok. Publisher never clicks it for you.

Keep Publisher open until you finish, and close that Chrome window before you prepare another video for the same account. **Publish all** doesn't use the browser.

If the wrong account is signed in, switch accounts in that window and verify it again. If TikTok changes its page, Publisher stops and tells you where. To delete these sessions, close Publisher and its Chrome windows and delete `%LOCALAPPDATA%/CATsoup Publisher/browser-profiles/tiktok/`.

## Enable Direct Post

Until TikTok audits your developer app, Direct Post only works with private accounts and videos that only you can see.

1. In your TikTok developer app, enable **Direct Post** under **Content Posting API** and get access to `video.publish`.
2. In Publisher, turn on **Enable Direct Post** in the TikTok credentials. It's off by default.
3. Reconnect each account in **Accounts** and accept the new permission. The account then shows **Inbox + Direct Post**.
4. In the episode, choose **Direct Post** above the editor, write the caption, choose a cover under **Thumbnail**, and approve the post.
5. Choose **Post on TikTok…**. Select who can watch the video, and if people can comment, use Duet or Stitch. Declare commercial or AI-generated content if it applies, accept TikTok's terms and confirm.

Direct Post isn't part of **Publish all**, because TikTok requires these choices for each video.

More: [browser posting, Direct Post and the TikTok review in detail](https://github.com/meruw/catsoup-publisher/blob/main/docs/publisher/TIKTOK.md) · [Login Kit](https://developers.tiktok.com/docs/en/login-kit-desktop) · [Content Posting API](https://developers.tiktok.com/docs/en/content-posting-api-get-started) · [Content Sharing Guidelines](https://developers.tiktok.com/docs/en/content-sharing-guidelines)
