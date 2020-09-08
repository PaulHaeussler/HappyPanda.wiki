The database will be set up automatically and will contain the following tables:

### imgs
PK is img_hash
```
- img_id       (AI)
- img_hash     (hash val from image bytes)
- img_page     (url to page where the image can be currently viewed on exhentai)
- file_size    (size of image on disk in bytes)
- img_width    (in px)
- img_height   (in px)
- local_path   (relative path to image, generally /[album]/[album_order]_[img_hash].jpg) [not sure about this one]
- added        (timestamp when first added)
```
### tags
PK is a compound of tag_name and tag_category
```
- tag_id        (AI) 
- tag_name      (e.g. ahegao, nakadashi, futanari ...)
- tag_category  (e.g. female, misc, artist ...)
- added         (timestamp when first added)
```
### albums
PK is album name
```
- album_id      (AI)
- album_name    (Album name, in english if available)
- album_name_jp (Album name in japanese, if available)
- added         (timestamp when first added)
```
### alb_img 
Cross table to link images to their album, PK is a compound of both ids
```
- img_id
- album_id
```
### alb_tag 
Cross table to link albums with their tags, PK is a compound of both ids
```
- tag_id
- album_id
```