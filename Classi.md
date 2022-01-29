
# **class** Anime

**Attributes:**

- `link`: Link dell'anime.
- `html`: Pagina web di Animeworld dell'anime.

**Methods:**

- [`getName`](./getname): Ottiene il nome dell'anime.
- `getTrama`: Ottiene la trama dell'anime.
- `getInfo`: Ottiene le informazioni dell'anime.
- `getEpisodes`: Ottiene tutti gli episodi dell'anime.

<hr>

### getName

Ottiene il nome dell'anime.
```python
def getName() -> str:
```
```python
return str # nome dell'anime
```

### getTrama
Ottiene la trama dell'anime.

```python
def getTrama() -> str:
```
```python
return str # trama dell'anime
```

### getInfo
Ottiene le informazioni dell'anime.

```python
def getInfo() -> Dict[str, str]:
```
```python
return {
 'Categoria': str,
 'Audio': str,
 'Data di Uscita': str,
 'Stagione': str,
 'Studio': str,
 'Genere': List[str],
 'Voto': str,
 'Durata': str,
 'Episodi': str,
 'Stato': str,
 'Visualizzazioni': str
}
```

### getEpisodes
Ottiene tutti gli episodi dell'anime.

```python
def getEpisodes() -> List[Episodio]
```
```python
return [
  Episodio, # Classe Episodio
  ...
]
```

# **class** Episodio
