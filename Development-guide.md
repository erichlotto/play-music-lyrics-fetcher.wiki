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

To develop a lyrics provider you must follow some conventions, please be aware that if some of this conventions isn't properly followed, the extension will become unresponsive.  
1. Create a new entry inside lyrics_providers/_priority.json (this file defines the priority for the providers)  
2. Create a new .js file inside lyrics_providers/ and make sure to include the method:  
`fetchLyrics(DOMArtist, DOMTrack)`: The method will receive the artist and track parsed from the DOM.

When a lyric is found, simply call:  
`onLyricsLoadFinished({
    "artist": "Artist Name Goes Here",
    "track": "Track Title Goes Here",
    "static": "Once Upon a time there was this evil Dr...",
    "timmed": [
        {
            "text": "First sentence",
            "enter": 3,
            "exit": 4
        },
        {
            "text": "Second sentence",
            "enter": 5,
            "exit": 5.3
        }]
}, DOMArtist, DOMTrack);` : timmed is the only optional field here.


If no lyrics are found, call:  
`onLyricsLoadError(DOMArtist, DOMTrack, "No lyrics found");`

Note: jQuery is available to use in this scope