# Classes summary

## Domain

| Class name | Field      | Type           | Example value                                                                                                           | Description                                            |
|------------|------------|----------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| SizeType   | -          | SizeType       | MB/GB                                                                                                                   | Type of digital measurement                            |
| Torrent    |            |                |                                                                                                                         | Torrent file attached to topic main post               |
|            | id         | long           | 6493575                                                                                                                 | Torrent id                                             |
|            | link       | String         | https://rutracker.org/forum/dl.php?t=6493575                                                                            | Torrent link                                           |
|            | magnetLink | String         | magnetLink = magnet:?xt=urn:btih:.....(long stuff))                                                                     | Magnet link                                            |
| Attach     |            |                |                                                                                                                         | Attach to main topic post                              |
|            | id         | long           | Attach id                                                                                                               | Attach id                                              |
|            | torrent    | Torrent        | torrent ( link = "https://rutracker.org/forum/dl.php?t=6493575", magnetLink = "magnet:?xt=urn:btih:.....(long stuff)" ) | Torrent file details                                   |
|            | size       | float          | 5.5                                                                                                                     | Size of file attached to topic (not torrent file size) |
|            | sizeType   | SizeType       | GB                                                                                                                      | Type of unit                                           |
| Category   |            |                |                                                                                                                         | Topic category                                         |
|            | id         | long           | 2073                                                                                                                    | Category id                                            |
|            | name       | String         | Electro, Electro-Freestyle, Nu Electro (lossless)                                                                       | Category name                                          |
| Topic      |            |                |                                                                                                                         | Topic                                                  |
|            | id         | long           | 649375                                                                                                                  | Topic id                                               |
|            | title      | String         | Fallout: New Vegas                                                                                                      |                                                        |
|            | categories | List<Category> | Categories[category values=...]                                                                                         | Collection of categories                               |
|            | attach     | Attach         | Attach(field values=...)                                                                                                | Topic main post attach                                 |

## Model