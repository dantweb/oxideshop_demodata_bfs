# oxideshop_demodata_bfs

New pictures for the OXID eShop EE demo data, generated with
[black-forest-labs/flux-2-klein-4b](https://replicate.com/black-forest-labs/flux-2-klein-4b)
from the original demo-data images. Each file has the same path, file name, format and
dimensions as the original, so a running shop shows the new pictures without database changes.

Contents:

- `out/pictures/` – 665 files in the layout of `source/out/pictures` (master product, category,
  manufacturer and wrapping pictures, `.webp` copies, ddmedia files and their thumbnails)
- `bin/oe-demodata-bfs-replace-images` – the script that copies the pictures into the shop

## Use on a running shop

Add the repository to the root `composer.json` of the shop project:

```json
"repositories": {
    "oxideshop_demodata_bfs": {
        "type": "vcs",
        "url": "https://github.com/dantweb/oxideshop_demodata_bfs"
    }
}
```

Install the package and replace the pictures:

```bash
composer require dantweb/oxideshop_demodata_bfs:dev-main
vendor/bin/oe-demodata-bfs-replace-images
```

The script:

1. copies every file from `out/pictures/` to `<project root>/source/out/pictures/` (existing files
   keep their owner and mode),
2. removes the resized copies of these pictures from `source/out/pictures/generated/`, so the shop
   builds them again from the new pictures.

It does not touch other files and does not change the database.

Options:

```bash
vendor/bin/oe-demodata-bfs-replace-images --dry-run                      # show counts, change nothing
vendor/bin/oe-demodata-bfs-replace-images /var/www/shop/source/out/pictures  # other target
```

Run the script as the user that owns the shop files (for example the web server user).
