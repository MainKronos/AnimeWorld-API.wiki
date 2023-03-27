# **class** Anime

**Attributes:**

- `link`: Link dell'anime.
- `html`: Pagina web di Animeworld dell'anime.

**Methods:**

- [`getName`](#getname): Ottiene il nome dell'anime.
- [`getTrama`](#gettrama): Ottiene la trama dell'anime.
- [`getInfo`](#getinfo): Ottiene le informazioni dell'anime.
- [`getEpisodes`](#getepisodes): Ottiene tutti gli episodi dell'anime.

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

**Attributes:**

- `number`: Numero dell'episodio.
- `links`: Lista dei server in cui è hostato l'episodio.  

**Methods:**

- [`download`](#download): Scarica l'episodio dal primo server funzionante della lista links.
- [`fileInfo`](#fileinfo): Recupera le informazione del file dell'episodio.

<hr>

### download

Scarica l'episodio dal primo server funzionante della lista links.

- `title`: Nome con cui verrà nominato il file scaricato.
- `folder`: Posizione in cui verrà spostato il file scaricato.
- `hook`: Funzione che viene richiamata varie volte durante il download; la funzione riceve come argomento un dizionario con le seguenti chiavi: 
  - `total_bytes`: Byte totali da scaricare.
  - `downloaded_bytes`: Byte attualmente scaricati.
  - `percentage`: Percentuale del progresso di download.
  - `speed`: Velocità di download (byte/s)
  - `elapsed`: Tempo trascorso dall'inizio del download.
  - `eta`: Tempo stimato rimanente per fine del download.
  - `status`: 'downloading' | 'finished' | 'aborted'
  - `filename`: Nome del file in download.
- `opt`: Lista per delle opzioni aggiuntive.
  - `'abort'`: Ferma forzatamente il download.

```python
def download(self, title: Optional[str]=None, folder: str='', *, hook: Callable[[Dict], None]=lambda *args:None, opt: List[str]=[]) -> Optional[str]:
```
```python
return str # File scaricato
```

### fileInfo

Recupera le informazioni del file dell'episodio.

```python
def fileInfo(self) -> Dict[str,str]:
```
```python
return {
  "content_type": str, # Tipo del file, es. video/mp4
  "total_bytes": int, # Byte totali del file
  "last_modified": datetime, # Data e ora dell'ultimo aggiornamento effettuato all'episodio sul server
  "server_name": str, # Nome del server
  "server_id": int, # ID del server
  "url": str # url dell'episodio
} 
```

# **class** Server

**Attributes:**

- `link`: Link del server in cui è hostato l'episodio.
- `Nid`: ID del server.
- `name`: Nome del server.
- `number`: Numero dell'episodio.

**Methods:**

- [`download`](#download-1): Scarica l'episodio.
- [`fileInfo`](#fileinfo-1): Recupera le informazioni del file dell'episodio.
- [`fileLink`](#filelink): Recupera il link diretto per il download del file dell'episodio.

<hr>

### download

Scarica l'episodio dal primo server della lista links.

- `title`: Nome con cui verrà nominato il file scaricato.
- `folder`: Posizione in cui verrà spostato il file scaricato.
- `hook`: Funzione che viene richiamata varie volte durante il download; la funzione riceve come argomento un dizionario con le seguenti chiavi: 
  - `total_bytes`: Byte totali da scaricare.
  - `downloaded_bytes`: Byte attualmente scaricati.
  - `percentage`: Percentuale del progresso di download.
  - `speed`: Velocità di download (byte/s)
  - `elapsed`: Tempo trascorso dall'inizio del download.
  - `eta`: Tempo stimato rimanente per fine del download.
  - `status`: 'downloading' | 'finished' | 'aborted'
  - `filename`: Nome del file in download.
- `opt`: Lista per delle opzioni aggiuntive.
  - `'abort'`: Ferma forzatamente il download.

```python
def download(self, title: Optional[str]=None, folder: str='', *, hook: Callable[[Dict], None]=lambda *args:None, opt: List[str]=[]) -> Optional[str]:
```
```python
return str # File scaricato
```

### fileInfo

Recupera le informazioni del file dell'episodio.

```python
def fileInfo(self) -> Dict[str,str]:
```
```python
return {
  "content_type": str, # Tipo del file, es. video/mp4
  "total_bytes": int, # Byte totali del file
  "last_modified": datetime, # Data e ora dell'ultimo aggiornamento effettuato all'episodio sul server
  "server_name": str, # Nome del server
  "server_id": int, # ID del server
  "url": str # url dell'episodio
} 
```

### fileLink

Recupera il link diretto per il download del file dell'episodio.

```python
def fileLink(self) -> str:
```
```python
return str # Link del file
```