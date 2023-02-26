# Shazam Search API

With the help of the well-known music recognition app Shazam, users can recognize tracks by listening to a brief sample of them. Developers can incorporate music recognition and search features into their own apps using Shazam's search API. We will go over the fundamentals of using the Shazam Search API on this notebook page.

## Getting Started

You must register for a Shazam API account and acquire an API key before you can begin using the Shazam Search API. You can reach the Shazam Search API endpoints using the API key.

### 1. Search by track title

This endpoint allows you to search for a track by title. You can provide a query parameter for the track title, and optionally, a limit parameter to limit the number of results returned.
`https://shazam.p.rapidapi.com/search?term=<track_title>&limit=<number_of_results>`

### 2. Search by artist name

This endpoint allows you to search for a track by artist name. You can provide a query parameter for the artist name, and optionally, a limit parameter to limit the number of results returned.
`https://shazam.p.rapidapi.com/search?term=<artist_name>&limit=<number_of_results>`

### 3. Search by lyrics

This endpoint allows you to search for a track by lyrics. You can provide a query parameter for the lyrics, and optionally, a limit parameter to limit the number of results returned.
`https://shazam.p.rapidapi.com/search?term=<lyrics>&limit=<number_of_results>`

## Authentication

To use the Shazam Search API, you will need to authenticate your API requests using your API key. You can include your API key in the headers of your requests.

<img width="600" alt="Screenshot 2023-02-25 at 21 43 43" src="https://user-images.githubusercontent.com/93736051/221374265-9ed99a64-9163-4f0d-8769-5ab7ef9ed2a3.png">

## Response Format

The Shazam Search API returns a JSON response containing information about the tracks that match the search query. The response includes the track title, artist name, album name, and other metadata about the track.



<img width="746" alt="Screenshot 2023-02-25 at 21 48 54" src="https://user-images.githubusercontent.com/93736051/221374479-f13b4cf0-7994-45bd-aaf0-b9ea5190379e.png">

## Conclusion

The Shazam Search API returns a JSON response containing information about the tracks that match the search query. 






