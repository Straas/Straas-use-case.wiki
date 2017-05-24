With StraaS, after a live is ended, the live will be transcoded to a VoD(video on demand) right after the live is ended. This VoD could bring significant value for content owner. For live content, interactions are crucial part of content. To provide the VoD audiences similar experiences as the live audiences, how to let the message replay as live is one of StraaS's key feature.

To achieve this feature, StraaS provides 2 steps practice:
1. [Archive the messages through server to server API after the live show is ended](#1-archive-the-messages)
2. Fetch old messages through SDK (Web, Android, iOS), StraaS provide convenient interface to help our customers to implement this feature.

We will introduce the detail of each step

### 1. Archive the Messages
Originally, you need to fetch the old messages through the [getMessages]() function, which is designed for fetching quickly changing messages for live scenario, so the interface and longer response time are sacrificed to fit this scenario. In messages replay, the requirements are quite different from live.

In messages replay, how to fetch large and fixed data and provide a **short response time** are the key factors. To achieve  this goal, we provide an API for [`Archive Messages`](https://github.com/StraaS/StraaS-web-document/wiki/Messaging-Service-Public-API#post-archive-messages) to archive a block of messages to facilitate the following step.

When using [`Archive Messages API`](https://github.com/StraaS/StraaS-web-document/wiki/Messaging-Service-Public-API#post-archive-messages), you need to decide
1. `archiveId`:  This id could be decided by yourself, and would be used to fetch the correct archive message in following step. For **best practice**, if each chat is mapping to single live event, we recommended to use `chatroomName` as the `archiveId`, . Otherwise, you could use `live event id` as the `archiveId`