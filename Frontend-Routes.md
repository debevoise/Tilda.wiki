# Frontend Routes

```bash
Root
 │  
 └── App
      ├── Main
      │    ├── Nav Column
      │    └── (main component display)
      └── Footer (media player)
```

The routes included below will render components in the main component display:

* `/` 
* `/search` 
* `/collection/:collection_name` 
* `/queue` 
* `/playlist/:id` 
* `/artist/:id` 
* `/artist/:id/about` 
* `/album/:id`
  * Album show page 
* `/track/:id`
  * Redirects to `/album/:album_id`  
* `/settings/account` 