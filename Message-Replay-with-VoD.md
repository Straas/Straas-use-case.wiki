
<img src="https://github.com/Straas/Straas-use-case/blob/master/asset/image/vod%20replay.jpg?raw=true" height="360">

With Straas, after a live is ended, the live will be transcoded to a VoD(video on demand) right after the live is ended (3 minutes at most). These VoDs could bring significant value for content owners. For live content, interactions are crucial part of content. To provide the VoD audiences similar experiences as the live audiences, how to let the message replay just like the content is in live is one of Straas's key goal.

To achieve this feature, Straas provides 2 steps practice:
1. [Archive the messages](#step-1-archive-the-messages): Through server to server API after the live show is ended
2. [Fetch archived messages](#step-2-fetch-archived-messages-through-sdk): Through SDK (Web, Android, iOS), Straas provide convenient interface to help our customers to implement this feature.

We introduce the detail of each step in following sections

###  Step 1: Archive the Messages
Originally, you need to fetch the old messages through the getMessages([web](https://straas.github.io/Straas-web-messaging/MessageManager.html), [android](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/messaging/ChatroomManager.html), [ios](https://straas.github.io/Straas-iOS-sdk/StraaSMessagingSDK/Classes/STSChatManager.html#/c:objc(cs)STSChatManager(im)getMessagesForChatroom:configuration:success:failure:)) function, which is designed for fetching quickly changing messages for live scenario, so the interface and longer response time are sacrificed to fit this scenario. In messages replay, the requirements are quite different from live.

In messages replay, how to fetch large and fixed data and provide a **short response time** are the key factors. To achieve  this goal, we provide an API for [`Archive Messages`](https://github.com/Straas/Straas-web-document/wiki/Messaging-Service-Public-API#post-archive-messages) to archive a block of messages to facilitate the following step.

When using [`Archive Messages API`](https://github.com/Straas/Straas-web-document/wiki/Messaging-Service-Public-API#post-archive-messages), you need to decide
1. `archiveId`:  This id could be decided by yourself, and would be used to fetch the correct archived messages in next step. For **best practice**, if each chat is mapping to a single live event, we recommended to use `chatroomName` as the `archiveId`, . Otherwise, you could use `live event id` as the `archiveId`
2. `oldestDate`, `latestDate`: Besides the archiveId, you also need to decide the time period. This period could be get in the next step.

3. `msgType`: For different use cases, you might want to archive different kinds of messages(The difference of `raw` and `text` is explain in [here](https://github.com/Straas/Straas-web-document/wiki/Messaging-Service-Concept#2-channel-of-messages)).

### Step 2: Fetch archived messages through SDK
After the message is properly archived, the sdk could fetch the correct bundle of archived messages by using `archiveId`.

Please refer to following link for api document:
1. [web sdk](https://straas.github.io/Straas-web-messaging/MessageManager.html): getArchivedMessages, getArchivedMessagesMeta
2. android sdk (5/24 online)
3. ios sdk (5/24 online)

Besides archived messages, if you also are Straas streaming cloud's customer, you can fetch [video detail](https://straas.github.io/Straas-web-document/#video-get-video-details) and the you could implement the messages replay by using the `live_started_at`, `live_ended_at` combine with the player playtime to fetch a short period of archive messages to achieve self-designed UI/UX.






### Samples
The samples are still under construction


