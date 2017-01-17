# Development Guide
Welcome to the development guide for Play Music Lyrics Extension. Every info here regards the v1 branch, not yet available to the public.

## Site Modules:

A site module is responsible to parse the DOM and extract relevant info for the extension. Consists simply of a .js file following some conventions:

1. The file name MUST be the return value of document.location.hostname appended by .js and must be located under site_modules/  
Example: `site_modules/www.youtube.com.js`, `site_modules/play.google.com.js`, etc
2. List of methods that MUST be present:  
`getDOMArtist()`: (String) Current artist name;  
`getDOMTrack()`: (String) Current track name;  
`getDOMAlbum()`: (String) Current album name (not used right now, but the method must be present. Should return 'Unknown' if this info cannot be found in page);  
`isDOMTrackAvailable()`: (Boolean) flag indicating if the info is available on screen (sometimes the player might be empty if there's no track playing);  
`getDOMTrackPosition()`: (Number) Track position, in seconds;  
`getDOMTrackDuration()`: (Number) Track length, in seconds;  
`getDOMTimeElapsedElement()`: (Element) the html element displaying the current position;

Note: jQuery is available to use in this scope

## Lyrics Providers:

Development instructions coming soon.