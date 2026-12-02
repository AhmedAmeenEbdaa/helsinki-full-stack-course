```mermaid
sequenceDiagram
    participant browser
    participant server
    Note right of browser: The browser saves the new note to notes array then redraws the page to show the notes
    Note right of browser: The browser sends a post request with "save note sequence" as payload
    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    server-->>browser: read the payload from the request and save it in notes array 
    deactivate server
```