this is from a conversation with Erin Fahy on April 19, 2016

#### Storage for our media files

##### streaming files

##### download files

 http://calculator.s3.amazonaws.com/index.html


#### Transcoding

We could upload preservation master and use AWS transcoder to get derivatives; and then remove the preservation master from AWS.

https://aws.amazon.com/elastictranscoder/

##### How
To use Amazon Elastic Transcoder, you:

- Create a transcoding pipeline that specifies the input Amazon S3 bucket, the output Amazon S3 bucket and storage class, and an AWS Identity and Access Management (IAM) role that is used by the service to access your files.
- Create a transcoding job by specifying the input file, output files, and transcoding presets to use (you can choose from a set of pre-defined transcoding presets – for example 720p - or create your own custom transcoding preset.) Optionally, you can specify thumbnails and job specific transcoding parameters like frame rate and resolution.

While you have transcoding jobs running on Amazon Elastic Transcoder, you can:
- Automatically receive status of your transcoding jobs via notifications.
- Query the status of transcoding jobs.
- Manage your transcoding jobs by stopping, starting or canceling them.

##### Pricing
- "Each output file is billed in whole minute increments where each partial minute is rounded up to the next full minute. Standard definition (SD) output is billed at half the rate of high definition (HD) output. HD is any output for which the resolution has at least 720 lines. Output that only contains audio content is charged at less than a third the price of SD output (see pricing table below.)"
- "Amazon S3 storage and data-transfer charges still apply for both input and output files."
- "A 10 minute source file in US West (Oregon) transcoded to an SD output will cost 10 x $0.015 = $0.15."



- we could set it up to run processing 


