Developer Guide

This page explains how the Spotify Blazor Client works under the hood and how to extend, modify, or build on top of it.
It’s written for developers of all levels — clear enough for beginners, structured enough for recruiters, and detailed enough for engineers who want to understand the flow.
1. Project Structure
text

Client/              // Blazor WebAssembly app
  Pages/             // Artist, Album, Now Playing, Login
  Components/        // AlbumGrid, ArtistCard, TrackRow, etc.
  Services/          // Spotify API client, token store, config loader
  Models/            // Typed C# models for Spotify API responses

Server/              // ASP.NET Core backend
  Controllers/       // OAuth exchange + refresh endpoints
  Services/          // Token handling logic
  Auth/              // Spotify OAuth helpers

Each folder has a single responsibility:

    Client handles UI, navigation, and API calls

    Server handles OAuth and protects secrets

    Models ensure strongly‑typed Spotify data

    Components keep UI reusable and maintainable

2. Authentication Flow (Developer Version)

Spotify requires OAuth 2.0 Authorization Code Flow.
text

Client → Spotify → Server → Client

Step-by-step

    Client redirects user to Spotify login

    Spotify returns an authorization code

    Client sends the code to the Server

    Server exchanges the code for:

        access_token

        refresh_token

    Client stores access_token

    Client requests refresh when token expires

This keeps secrets off the client and ensures secure token handling.
3. Backend OAuth Code
csharp

[HttpPost("exchange")]
public async Task<IActionResult> Exchange([FromBody] AuthCodeRequest req)
{
    var tokens = await _auth.ExchangeCodeAsync(req.Code);
    return Ok(tokens);
}

This endpoint converts Spotify’s authorization code into usable tokens.
4. Spotify API Client (Blazor)

The Blazor client uses HttpClient with typed models.
csharp

public async Task<SpotifyArtist> GetArtistAsync(string id)
{
    await RefreshIfNeededAsync();

    var req = new HttpRequestMessage(
        HttpMethod.Get,
        $"https://api.spotify.com/v1/artists/{id}"
    );

    req.Headers.Authorization =
        new AuthenticationHeaderValue("Bearer", _tokens.AccessToken);

    return await _http.SendAsync(req)
        .Result.Content.ReadFromJsonAsync<SpotifyArtist>();
}

This pattern is repeated for albums, tracks, and search.
5. UI Components

Blazor components keep the UI modular.
Album Grid Example
razor

<div class="album-wrap">
    @foreach (var album in Albums)
    {
        <div class="album-item"
             @onclick="@(() => Navigation.NavigateTo($"/album/{album.Id}"))">

            <img src="@album.Images.FirstOrDefault()?.Url"
                 class="album-cover-small" />

            <div class="album-title">@album.Name</div>
        </div>
    }
</div>

This component is used across artist pages and search results.
6. Typed Models

Spotify responses are mapped to C# classes:
csharp

public class SpotifyAlbum
{
    public string Id { get; set; }
    public string Name { get; set; }
    public List<SpotifyImage> Images { get; set; }
    public SpotifyTrackList Tracks { get; set; }
}

Typed models make the app easier to maintain and debug.
7. Adding New Features

Here are common extension points:
Add a new API endpoint

Modify:

    SpotifyApi.cs

    Add a new method (e.g., GetPlaylistAsync)

    Add new models if needed

Add a new page

Create:

    /Pages/NewPage.razor

    Add route

    Inject SpotifyApi

Add a new component

Create:

    /Components/NewComponent.razor

    Use it inside pages

Add new styles

Modify:

    wwwroot/css/app.css

    Or add scoped styles inside components

8. Common Issues
text

Login not working:
  - Redirect URI mismatch between Spotify dashboard and appsettings.json

Blank data:
  - Access token expired
  - Server not running

Playback issues:
  - Spotify Premium required

9. Development Tips
text

// Keep components small
// Keep API calls typed
// Keep secrets on the server
// Keep navigation predictable
// Keep token refresh automatic

These principles make the project easy to extend.