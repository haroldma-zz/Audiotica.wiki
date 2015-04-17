## Plugin Types

Different ideas have different needs and the variety of plugin type helps with making each of the plausible.

### Lyrics

Audiotica will request lyrics from each provider until one returns the string containing them.

  Name        |  Description
------------- | -------------
params        |  title:*string* and artist:*string*
return type   |  *string* (lyrics text)
max time      |  *30* seconds


### Mp3 Provider

Expand *Audiotica's* music reach by adding more providers.

  Name        |  Description
------------- | -------------
params        |  *title*:string and *artist*:string
return type   |  *song*[]
max time      |  *30* seconds


### Triggered

Various trigger exists, each suiting a different need.

#### Periodical

Runs every three hours in the background.

  Name        |  Description
------------- | -------------
params        |  **N/A**
return type   |  *void*
max time      |  **defined in config file**

#### Startup

Runs every time the app is launched.

  Name        |  Description
------------- | -------------
params        |  **N/A**
return type   |  *void*
max time      |  **defined in config file**

#### Song saved

Runs for each song saved.

  Name        |  Description
------------- | -------------
params        |  song:**song**
return type   |  *void*
max time      |  **defined in config file**