1. No non-safari audio streaming
 * DASH does not exist for audio.
 * Potential that Video.js could play audio using HLS on non-safari browsers
1. Non safari video streaming
 * Working under http
 * Will work under https once we have certs in place
1. Video streaming of open content **(Done)**
1. Video streaming of protected content
 * Auth challenge link in progress
 * Working under Safari
 * Dash.js has a [pending PR](https://github.com/Dash-Industry-Forum/dash.js/pull/1392) to addressing this

| Browser | Audio | Video | Protected
|--------:|:-----:|:-----:|:---------:|
|Safari   |X      |X      |X          |
|Chrome   |       |X*     |X**        |
|Firefox  |       |X*     |X**        |
|Opera    |       |X*     |X**        |

\* Requires HTTPS, waiting on certs

\** Requires fix in Dash.js player
