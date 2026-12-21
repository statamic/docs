---
title: Assets
meta_title: Assets Fieldtype
intro: Any time you want to list, display, or work with assets (external files with enhanced abilities), this is the way to do it. Upload, browse, reorder, delete, and even manage field data on individual assets.
description: Upload files and use the Asset Browser to pick from existing files in your Asset Containers.
screenshot: fieldtypes/screenshots/v6/assets-list.webp
screenshot_dark: fieldtypes/screenshots/v6/assets-list-dark.webp
options:
  -
    name: allow_uploads
    type: bool
    description: |
      Enable to allow uploading new files into the container. Default: `true`.
  -
    name: aspect_ratio
    type: string
    description: |
      The ratio of the preview in `full` mode. Only affects the Control Panel, not the original asset or your front end. Options: `8/3`, `2/1`, `16/9`, `3/2`, `4/3`, `1/1`, `3/4`, `2/3`, `9/16`. Default: `8/3`.
  -
    name: container
    type: string
    description: |
      The name of the desired [asset container](/assets#containers) to use for browsing, uploading, and managing assets. _Required when the site has more than one container._
  -
    name: folder
    type: string
    description: >
        The folder (relative to the container) to begin browsing. Default: the root folder of the container.
  -
    name: dynamic
    type: string
    description:
        Assets will be placed in a subfolder based on the value of this field. See [dynamic folders](#dynamic-folders). You may use `id`, `slug`, or `author`.
  -
    name: min_files
    type: int
    description: >
      The minimum number of allowed files. Leave empty for no minimum.
  -
    name: max_files
    type: int
    description: >
      The maximum number of allowed files. Set to `null` for unlimited. If set to `1`, will be saved as a string instead of an array. Default: `null`.
  -
    name: mode
    type: string
    description: >
      Set to `list` to use the table layout mode, `grid` to use the grid mode with larger thumbnails, `compact` to use small square thumbnails, or `full` to use a large preview. See [UI modes](#ui-modes). Default: `list`.
  -
    name: query_scopes
    type: string
    description: >
      Allows you to specify a [query scope](/extending/query-scopes-and-filters#scopes) which should be applied when retrieving selectable assets. You should specify the query scope's handle, which is usually the name of the class in snake case. For example: `MyAwesomeScope` would be `my_awesome_scope`.
  -
    name: restrict
    type: bool
    description: >
      If `true`, navigation within the asset browser will be disabled. Your users will be restricted to a specified container and folder. Default: `false`.

id: d0c65546-74f1-4a15-89d5-1562a95ee2c6
---
## Overview

The assets fieldtype is used to manage and relate files with your entries. From the fieldtype you can manage custom fields on the assets themselves (learn more about that in the [assets guide](/assets)), preview full size images or rich media files, and even set focal points for cropping.

Files are rearrangeable via drag-and-drop.

## UI Modes

The list mode is shown in the previous screenshot, while the grid mode is shown below. There are no functional differences, only visual ones. List mode is more compact – useful if you're not primarily managing images.

<figure>
  <img src="/img/fieldtypes/screenshots/v6/assets-grid.webp" alt="Assets List mode" class="u-hide-in-dark-mode">
  <img src="/img/fieldtypes/screenshots/v6/assets-grid-dark.webp" alt="Assets List mode" class="u-hide-in-light-mode">
  <figcaption>List mode reveals a fanny pack in all its glory. And if you’re British—go on, have a little chuckle.</figcaption>
</figure>

Compact mode shows selected assets as small square thumbnails alongside a button for adding more. It's designed for tight layouts, like inside a [Grid](/fieldtypes/grid) or [Replicator](/fieldtypes/replicator) field.

```yaml
image:
  type: assets
  mode: compact
```

Full mode shows the first asset as a large, full-width preview that respects its focal point and zoom. It's designed for "hero" style images. When more than one asset is allowed, any additional assets are shown as compact thumbnails below it.

The preview uses an `8/3` aspect ratio by default, which you can change with the `aspect_ratio` option. This only affects the Control Panel—it doesn't crop the original asset or change how it's displayed on your front end.

```yaml
hero_image:
  type: assets
  mode: full
  aspect_ratio: 16/9
  max_files: 1
```

## Data Structure

Data is stored as an array of image paths _relative to the asset container_. Each asset's full URL is generated dynamically on the frontend based on the image path and its container. This allows containers to be a bit more portable by avoiding fully hardcoded file paths.

If `max_files` is set to `1`, a string will be saved instead of an array.

``` yaml
# Default YAML
gallery_images:
  - fresh-prince.jpg
  - dj-jazzy-jeff.jpg
  - uncle-phil.jpg

# With max_files: 1
hero_image: surf-boards.jpg
```

## Templating

The Asset fieldtype uses [augmentation](/augmentation) to automatically relate the files with their Asset records, pull in custom and meta data, and resolve all image paths based on the container.

::tabs

By using a tag pair syntax, you'll be able to output variables for each asset:

```antlers
{{ gallery_images }}
    <img src="{{ url }}" alt="{{ alt }}" />
{{ /gallery_images }}

{{ hero_image }}
    <img src="{{ url }}" alt="{{ alt }}" />
{{ /hero_image }}
```
::tab

You can use the `@foreach` directive to loop over each asset and output its variables:

```blade
@foreach ($gallery_images as $asset)
    <img src="{{ $asset->url }}" alt="{{ $asset->alt }}" />
@endforeach

{{-- Assuming $hero_image is max_files: 1 --}}
<img src="{{ $hero_image->url }}" alt="{{ $hero_image->alt }}" />
```

::


```html
<img src="/assets/fresh-prince.jpg" alt="Will Smith as the Fresh Prince" />
<img src="/assets/dj-jazzy-jeff.jpg" alt="Jeffrey Allen Townes as DJ Jazzy Jeff" />
<img src="/assets/uncle-phil.jpg" alt="James Avery as Uncle Phil" />

<img src="/assets/surf-boards.jpg" alt="3 colorful surf boards" />
```

The same tag pair syntax can be used regardless of your `max_files` setting.

::tabs

If you have `max_files: 1`, you can also use a single tag syntax to directly use a variable inside the asset. Without a second tag part, the URL will be used.

```antlers
{{ hero_image }}
{{ hero_image:url }}
{{ hero_image:alt }}
```

::tab

If you have `max_files: 1`, you can use property access to output variables within the asset. When output as a string, the URL will be used.

```blade
{{ $hero_image }}
{{ $hero_image->url }}
{{ $hero_image->alt }}
```

::

```html
/assets/surf-boards.jpg
/assets/surf-boards.jpg
3 colorful surf boards
```

### Variables

Inside an asset variable's tag pair you'll have access to the following variables.

| Variable | Description |
|----------|-------------|
| `url` | Web-friendly URL to the file. |
| `path` |  Path to the file relative to asset container |
| `permalink` |  Absolute URL to the file including your site URL. |
| `basename` | Name of the file with file extension |
| `blueprint` | Which blueprint is managing the asset container |
| `container` | Which asset container the file is in |
| `edit_url` | URL to edit asset in the Control Panel |
| `extension` | File extension |
| `filename` | Name of the file without file extension |
| `folder` | Which folder the file is in |
| `is_audio` | `true` when file is one of `aac`, `flac`, `m4a`, `mp3`, `ogg`, or `wav`. |
| `is_image` | `true` when file is one of `jpg`, `jpeg`, `png`, `gif`, or `webp`. |
| `is_svg` | `true` when file is an `svg`. |
| `is_pdf` | `true` when file is a `pdf`. |
| `is_video` | `true` when file is one of `h264`, `mp4`, `m4v`, `ogv`, `webm`, `mov`, `mpeg`, `mpg`, or `mkv`. |
| `last_modified` | Formatted date string of the last modified time |
| `last_modified_instance` | [Carbon][carbon] instance of the last modified time |
| `last_modified_timestamp` | Unix timestamp of the last modified time |
| `size` | Pre-formatted file size (`3.48 MB`) |
| `size_b` | File size in bytes |
| `size_kb` | File size in kilobytes |
| `size_mb` | File size in megabytes |
| `size_gb` | File size in gigabytes |

### Image Assets

| Variable | Description |
|----------|-------------|
| `height` | height of an image, in pixels |
| `width` | width of an image, in pixels |
| `focus_css` | CSS `background-image` property for a focal point
| `orientation` | Is one of `portrait`, `landscape`, `square`, or `null`. |
| `ratio` |  An image's ratio (`1.77`) |

:::tip
You can use [Glide](/tags/glide) to crop, flip, sharpen, pixelate, and perform other sweet image manipulations.
:::

### Asset Field Data

::tabs
All custom data set on the assets will also be available inside the asset tag loop.

```antlers
{{ gallery_images }}
  <figure>
    <img src="{{ url }}" alt="{{ alt }}">
    <figcaption>{{ caption }}</figcaption>
  </figure>
{{ /gallery_images }}
```

::tab

All custom data set on the assets will also be available on the asset instance.

```blade
@foreach ($gallery_images as $image)
    <img src="{{ $image->url }}" alt="{{ $image->alt }}" />

    @if ($caption = $image->caption)
    <figcaption>{{ $caption }}</figcaption>
    @endif
@endforeach
```

::

## Dynamic Folders

In addition to selecting which container and folder assets will be uploaded into, you may configure the field to have a dedicated subfolder based on an entry's value.

For example, you may want to place all the images for a blog post in its own directory.

```yaml
type: assets
container: images
folder: blog
dynamic: slug
```

This would result in `image.jpg` being uploaded to `path/to/images/blog/my-entry-slug/image.jpg`.

You may target the entry's `id`, `slug`, or `author` values.

:::warning
The values are *not* kept in sync. For example, if you change the entry's slug, the asset folder will not be renamed. You may rename the folder manually via a control on the field, or within the asset browser.
:::


[carbon]: https://carbon.nesbot.com/guide/getting-started/introduction.html
