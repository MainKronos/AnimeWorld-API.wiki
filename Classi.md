# **class** Anime
### Anime(link)
**Parameters**
* **link** ( [str](https://docs.python.org/3/library/stdtypes.html#str) ) – Link della pagina dell'anime.

## Attributes
* ### link
**Returns**
> Il link passato durante la creazione dell'istanza Anime.

**Return type**
> [str](https://docs.python.org/3/library/stdtypes.html#str)

* ### html
**Return**
> La pagina di AnimeWorld dell'anime.

**Return type**
> [bytes](https://docs.python.org/3/library/stdtypes.html#bytes)

## Methods
* ### getServer()
**Raises**
> [AnimeNotAvailable]()– Se l'anime esiste ma gli episodi non sono ancora usciti.

**Return**
> Lista di ID dei server in cui vengono ospitati gli episodi.

**Return type**
> List[ [int](https://docs.python.org/3/library/functions.html#int) ]

* ### getTrama()
**Return**
> La trame dell'anime.

**Return type**
> [str](https://docs.python.org/3/library/stdtypes.html#str)

* ### getInfo()
**Return**
> Un dizionario contenente le informazoni dell'anime.

**Return type**
> [dict](https://docs.python.org/3/library/stdtypes.html#dict)

* ### getName()
**Return**
> Il nome dell'anime.

**Return type**
> [str](https://docs.python.org/3/library/stdtypes.html#str)

* ### getEpisodes()
**Raises**
> [AnimeNotAvailable]() – Se l'anime esiste ma gli episodi non sono ancora usciti.

**Return**
> La lista degli episodi dell'anime.

**Return type**
> List[ [Episodio]() ]