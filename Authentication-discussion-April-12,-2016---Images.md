(You can get a zoomable image if you open the image URL in a separate tab/page.)

#### Avalon <-> Wowza

![Avalon <-> Wowza](images/IMG_1609.jpg)

#### sul-embed -> stacks <-> Wowza

Lynn's diagram here https://consul.stanford.edu/display/GAL/Media+Stacks 
based on image below, which is based on our discussion.

![embed/stacks wowza draft](images/IMG_1610.jpg)

#### List of Questions
- will media/wowza url be exposed?
  - will authzn be broken if it is?
    - A: we can force wowza to require authzn token within a wowza "app"
  - can we avoid wowza url exposure?
  - can we encrypt timestamps or msg or whatever so that wowza server can interpret them?
- can we make token creation into a service
  - stacks refactored to use it
  - wowza configuration of API calls would use it
- Will a playlist on stacks be able to refernce wowza  (playlist.m3o8 chunklist ...)
- Pause/Play - how will this interact with authentication token timeouts / session 

![List of Questions](images/IMG_1611.jpg)