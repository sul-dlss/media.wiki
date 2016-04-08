There is a Media Cache Users Guide, only 45 pages:  http://www.wowza.com/resources/WowzaStreamingEngine_MediaCacheUsersGuide.pdf

- "Media Cache is very flexible and extendable. It can retrieve content from HTTP-based servers that support HTTP/1.1 range requests, from network-attached file systems, and from cloud data storage services."
- "When content hasn't been watched for a specified period of time, Media Cache empties the cache to make room for new content."
- "Stores define where on demand file sources are cached by Wowza Streaming Engine software when requested by clients."
  - "You can configure multiple stores to cache content on multiple volumes on a single computer. You can also use RAID storage devices and create a single store from multiples disks. Cached files are stored in a two-tier directory structure in the location that you specify."
  - "If you want to use multiple disks for cache storage, you must add a store for each location."
- "Sources are the locations from which Wowza Streaming Engine software retrieves the content to be cached."
  - "Media Cache sources are the locations where Wowza Streaming Engine software can find the incoming content to cache in stores"
    - "HTTP-based servers that support HTTP/1.1 range requests."
    - "Network-attached file systems, including network file systems and any device that's recognized as a disk by the operating system."
    - also Amazon S3 cloud and Microsoft Azure


##### Wowza forum post on using MediaCache
https://www.wowza.com/forums/showthread.php?46127-media-cache-for-files-store-on-the-same-machine

Relevant comments:
“If your content is already stored on the same local disk, then Media Cache won't bring any improvements.

Media Cache will help you if you have a multiple server setup, …, and the video files are stored on a network storage drive, or a remote web server. In this case, it is not efficient to store all your video files on each of the Wowza servers from your streaming platform. You can store the videos in a central location, and have the Wowza servers, using the Media Cache feature, retrieve and cache locally and deliver only the video on demand files that are being requested by the playback clients.”

“Media Cache is improving the delivery from Wowza to the playback clients. It is requesting one the media file from the content storage location once, caching it locally, and delivering it to the playback clients as soon as it is requested.”
