# def find
Utilizza le API interne ad Animeworld per ricercare un anime.
```python
def find(keyword: str) -> List[Dict]:
```
- `keyword`: Il nome dell'anime o una porzione di esso.
```python
return [
  {
    "id": int, # ID interno di AnimeWorld
    "name": str, # Nome dell'anime
    "jtitle": str, # Nome giapponese (con caratteri latini)
    "studio": str, # Studio dell'anime
    "release": datetime, # Giorno, Mese e Anno della release dell'anime
    "episodes": int, # Numero di episodi
    "state": str, # Es. "0", "1", ...
    "story": str, # Trama dell'anime
    "categories": List[dict], # Es. [{"id": int, "name": str, "slug": str, "description": str}]
    "image": str, # Link dell'immagine di copertina
    "durationEpisodes": str, # Durata episodio
    "link": str, # Link dell'anime
    "createdAt": str, # Es. "2021-10-24T18:29:34.000Z"
    "language": str, # Es. "jp
    "year": str, # Anno di rilascio dell'anime
    "dub": bool, # Se è doppiato o meno
    "season": str, # Es. "winter"
    "totViews": int, # Numero totale di visite alla pagina AnimeWolrd
    "dayViews": int, # Numero giornaliero di visite alla pagina AnimeWolrd
    "weekViews": int, # Numero settimanale di visite alla pagina AnimeWolrd
    "monthViews": int, # Numero mensile di visite alla pagina AnimeWolrd
    "malId": int, # ID di MyAnimeList dell'anime
    "anilistId": int, # ID di AniList dell'anime
    "mangaworldId": int, # ID di MangaWorld dell'anime
    "malVote": float, # Valutazione di MyanimeList
    "trailer": str # Link del trailer dell'anime
  }
]
```