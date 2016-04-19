From a conversation with Erin Fahy on April 19, 2016;  We could consider AWS for both media storage and for transcoding.

### Storage for our media files

Costs for AWS storage keep going down.   http://calculator.s3.amazonaws.com/index.html

##### price points:
- depends on storage class:  https://aws.amazon.com/s3/storage-classes/
  - Standard:  
    - "high durability, availability, and performance object storage for frequently accessed data"
    - ideal for "cloud applications, dynamic websites, content distribution, mobile and gaming applications, and big data analytics."
  - Infrequent:  
    - "accessed less frequently, but requires rapid access when needed."
    - "ideal for long-term storage, backups"
    - "high durability, throughput, and low latency of Amazon S3 Standard, with a low per GB storage price and per GB retrieval fee." This combination of low cost and high performance make Standard - IA 
  - Archive:  
    - "for data that is rarely accessed and a retrieval time of several hours is suitable."
    - "Amazon Glacier is a secure, durable, and extremely low-cost storage service for data archiving."
    - think preservation masters

###### streaming files
- file formats/densities for adaptive bitrate streaming from wowza server (if we can hook up Wowza to AWS storage for streaming)

###### download files
- file formats / densities for downloading media files.


### Transcoding

We could upload preservation master and use AWS transcoder to get derivatives; and then remove the preservation master from AWS.  Pricing is by the minute for source file and by the format(?) of the output file. As well as storage and data-transfer costs.

https://aws.amazon.com/elastictranscoder/

##### How
To use Amazon Elastic Transcoder, you:

- Create a transcoding pipeline that specifies the input Amazon S3 bucket, the output Amazon S3 bucket and storage class, and an AWS Identity and Access Management (IAM) role that is used by the service to access your files.
- Create a transcoding job by specifying the input file, output files, and transcoding presets to use (you can choose from a set of pre-defined transcoding presets – for example 720p - or create your own custom transcoding preset.) Optionally, you can specify thumbnails and job specific transcoding parameters like frame rate and resolution.

While you have transcoding jobs running on Amazon Elastic Transcoder, you can:
- Automatically receive status of your transcoding jobs via notifications.
- Query the status of transcoding jobs.
- Manage your transcoding jobs by stopping, starting or canceling them.

NOTE:
- No Dash?   See "Formats" section:  https://aws.amazon.com/elastictranscoder/details/

##### Pricing
- "Each output file is billed in whole minute increments where each partial minute is rounded up to the next full minute. Standard definition (SD) output is billed at half the rate of high definition (HD) output. HD is any output for which the resolution has at least 720 lines. Output that only contains audio content is charged at less than a third the price of SD output (see pricing table below.)"
- "Amazon S3 storage and data-transfer charges still apply for both input and output files."
- "A 10 minute source file in US West (Oregon) transcoded to an SD output will cost 10 x $0.015 = $0.15."


