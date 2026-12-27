---
layout: guide
order: 3
title: Accounts and uploads
permalink: /guides/uploads/
---
# Edit and publish an episode

Publishing an episode takes four steps: write each post, approve it, send it and check the result. If a button is disabled, hover over it to see why.

## Connect your accounts

Each platform has one account for Spanish and one for English. Open **Accounts**, select **ES** or **EN** and connect the platform. The same account can't be used for both languages.

- **Set up credentials** appears if the platform still needs its developer credentials. You enter them once for both languages.
- **Change** replaces an account and **Remove** deletes its connection from this PC.
- Drafts belong to an account. If you connect a different one, it starts with its own drafts. Reconnect the first one and its drafts come back.

## Write the posts

Select an episode and **ES** or **EN**, then choose a platform above the editor. Write the title, description and hashtags. Publisher saves while you type, and **Save draft** confirms it. **Restore draft** goes back to the last saved text, but it isn't an undo history.

Choose what happens to the post with the selector above the editor:

| Platform | As a draft | Publish now |
| --- | --- | --- |
| [YouTube](https://publisher.meruw.dev/guides/youtube/) | Private video on your channel | Public video, or your private video made public |
| [TikTok](https://publisher.meruw.dev/guides/tiktok/) | Video in your TikTok inbox, which you finish in TikTok | Direct Post, after an optional setup |
| [Instagram and Facebook](https://publisher.meruw.dev/guides/meta/) | Draft on this PC only | Reel on your profile or Page |
| [X](https://publisher.meruw.dev/guides/x/) | Draft on this PC only | Finish it in your browser for free, or post with paid API access |

To change where new posts start, open **Settings → Publishing defaults → Manage publishing**. Posts you already have don't change.

## Choose a thumbnail

Open **Thumbnail** in the editor before you approve the post. Pause the video and select **Use this frame**, or use **Choose image** for a PNG or JPG.

| Platform | Options |
| --- | --- |
| YouTube | A frame, or an image up to 2 MiB and 4096 pixels per side |
| Instagram and TikTok Direct Post | A frame. It can't be changed after the upload starts |
| TikTok inbox | Choose it in the TikTok app |
| Facebook and X | Not available |

On YouTube, your channel needs permission to use custom thumbnails. If only the thumbnail fails, the video stays up and **Apply thumbnail** tries again with the image alone.

## Approve

Watch the final video with sound, check the text, the account and the mode, and choose **Approve post**. This approves the post for that account only. If you change the text, the thumbnail, the mode or the video, you have to approve it again.

**Production approval missing** means the episode itself isn't approved yet. Whoever is responsible for the production approves it in the [delivery package](https://github.com/meruw/catsoup-publisher/blob/main/contracts/delivery/CONTRACT.md), and then you refresh Publisher. The demo can't be sent.

## Send

- **One platform:** use the send button above the editor. Its name says what it does, such as **Upload privately…** or **Publish on Instagram…**.
- **All platforms:** **Publish all…** sends the posts of the selected language. It's available when every connected account has an approved post, and you can leave out the ones you don't want. TikTok Direct Post isn't included, because TikTok requires its own confirmation.

Before anything is sent, Publisher asks you to confirm the language. Play the video, check the accounts and select **Send Spanish video** or **Send English video**. Publisher doesn't listen to the audio, so this is the moment to notice a mix-up.

If one platform fails, the others continue.

## Follow the uploads

Open **Uploads** at the bottom of the sidebar. You can keep working on other episodes, but keep Publisher open. Minimizing it is fine. If you force it to close, the videos that were waiting aren't sent, and you have to send them again.

**Waiting** uploads can be cancelled. **History** shows the results of earlier sessions.

## Check the result

| Status | What it means |
| --- | --- |
| **Private video** | It's uploaded, but only you can see it |
| **TikTok inbox** | TikTok accepted it. Finish the post in the TikTok app |
| **Limited visibility** | It's on TikTok for the people you chose |
| **Published** | It's public |
| **Failed** | It wasn't published |
| **Check result** | Publisher doesn't know if it worked |

For **Check result**, look for the video on the platform first, including private videos in YouTube Studio. Choose **Allow another attempt** only if it isn't there. After a crash, this option appears after 30 minutes. Publisher won't send the same video twice to the same account, so you don't end up with duplicates.

For Instagram, choose **Check and finish on Instagram**. If the video already arrived, Publisher publishes it without uploading it again.

### Resend a TikTok inbox transfer

TikTok can take a while to show the notification, so wait before you send a video again. If it never appears, open the TikTok post and choose **Inbox / API → Resend to inbox… → Enable another send**. Then approve and send it as usual. If both copies arrive, publish only one.

## Find posts and episodes

**Posts** has one row for each video. Search by title or account, or use **Filters** to see what's not sent, in progress, sent or needs attention. Select a video and an account to see its status, and **Open post** to edit it. **Refresh posts** reloads what's saved on this PC. It doesn't ask the platforms.

**Pending episodes** in the sidebar are the ones you still have to send. An episode leaves the list when it's published, or in the TikTok inbox, on all your connected accounts. X doesn't count. You can still find it in **Posts**.

## Dates and statistics

Dates use this PC's time zone. **Published** is the date reported by YouTube or Instagram. **Publication confirmed** is when Publisher received the confirmation. Posts that you finish by hand in TikTok or X don't have a publication date here.

To see the counts of a video, open **Posts**, select it and choose **Statistics**:

| Platform | Counts |
| --- | --- |
| YouTube | Views, likes and comments |
| Instagram and Facebook | Likes and comments |
| TikTok and X | Not available |

They update when you open the page or select **Refresh statistics**. Publisher saves them on this PC for up to a year to draw the chart. The chart starts the first time you look, so earlier numbers aren't in it. If a platform hides a count, it's left out.

The technical details of transfers, receipts and recovery are in [Uploads in detail](https://github.com/meruw/catsoup-publisher/blob/main/docs/publisher/UPLOADS.md).
