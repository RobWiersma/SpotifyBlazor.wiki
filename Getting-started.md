What You Need Before You Start

    .NET 8 SDK  
    This project uses modern .NET, so make sure you have version 8 installed.

    Spotify Developer Account  
    You’ll need access to the Spotify Developer Dashboard.

    Client ID + Client Secret  
    These are generated inside your Spotify Developer app.

    A Redirect URI  
    Example:
    Code

    https://localhost:5001/callback

You’ll add these values to the server’s configuration file.
1. Clone the Repository
bash

git clone https://github.com/RobWiersma/spotify-blazor-client
cd spotify-blazor-client

2. Configure Spotify Credentials

Open the server’s appsettings.json file and add your Spotify keys:
jsonc

{
  "Spotify": {
    "ClientId": "YOUR_CLIENT_ID",
    "ClientSecret": "YOUR_CLIENT_SECRET",
    "RedirectUri": "https://localhost:5001/callback"
  }
}

These values allow the app to authenticate with Spotify.
3. Run the Backend (ASP.NET Core)

The backend handles OAuth login and token refresh.
bash

dotnet run --project Server

You should see the server start on https://localhost:5001.
4. Run the Blazor WebAssembly Client
bash

dotnet run --project Client

This launches the UI in your browser.
5. Log In With Spotify

When the app loads:

    Click Log In

    You’ll be redirected to Spotify’s login page

    Approve the permissions

    You’ll be redirected back into the app

Once logged in, you can browse:

    Artists

    Albums

    Tracks

    Now Playing info

All data comes directly from Spotify’s API.
Troubleshooting

    Login not working?  
    Check that your Redirect URI in Spotify matches exactly what’s in appsettings.json.

    Blank pages?  
    Make sure both the Server and Client projects are running.

    Playback issues?  
    Spotify requires Premium for playback features.