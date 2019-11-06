System and site options are stored in YAML format respectively in `config/system.yml` and `config/site.yml`.

## System options

### General options
| Option  | Description |Default|
|---------|-------------|-------|
|`charset`| Set the default charset used in `<meta>` tag | `utf-8` |

### Date options
|    Option   | Description |Default|
|-------------|-------------|-------|
|`date.format`| Set the date (day, month, year) format according to PHP `time()` [function documentation](https://www.php.net/manual/en/function.date.php#refsect1-function.date-parameters) | `m/d/Y` |
|`date.hour_format`| Set the hour (hour, minutes, seconds) format according to PHP `time()` [function documentation](https://www.php.net/manual/en/function.date.php#refsect1-function.date-parameters) | `h:i A` | 
|`date.timezone`| Set the default timezone (see PHP documentation for a [list of supported timezones](https://www.php.net/manual/en/timezones.php)) | `UTC` |
|`date.week_starts`| Set the first day of the week (`0` means Saturday, `1` Monday) | `0` |

### Multi-language options
|    Option   | Description |Default|
|-------------|-------------|-------|
|`languages.available`| Array of available language codes (e.g. `it`, `en`, `de`)| `[]` |
|`languages.default`| Set the default language code from the available ones | (none) |
|`languages.http_preferred`| Whether to use the language preferred by the browser according to HTTP negotiation rules based on the [`Accept-Language` header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept-Language) (`true` or `false`)| `false` |

### Content options
|    Option   | Description |Default|
|-------------|-------------|-------|
|`content.path`| Pages directory | `/content/` |
|`content.extension`| Page files extension | `.md` |

### Files options
|    Option   | Description |Default|
|-------------|-------------|-------|
|`files.allowed_extensions`| Array containing accepted file extensions for uploads | `[.jpg, .jpeg, .png, .gif, .svg, .pdf]`|


### Parsers options
|    Option   | Description |Default|
|-------------|-------------|-------|
|`parsers.use_php_yaml`| Whether to use the PHP YAML extensions to `parse`, `emit` YAML files or both (`all`) | `parse` |

### Templates options
|    Option   | Description |Default|
|-------------|-------------|-------|
|`templates.path`| Templates directory | `/templates/` |
|`templates.extension`| Template files extension | `.php` |

### Pages options
|    Option   | Description |Default|
|-------------|-------------|-------|
|`pages.index`| Index page route | `index` |
|`pages.error`| Error page route | `404` |

### Cache options
|    Option   | Description |Default|
|-------------|-------------|-------|
|`cache.enabled`| Whether to enable cache (`true` or `false`) | `false` |
|`cache.path`| Cache directory (`/cache/` by default) | `/cache/` |
|`cache.time`| Cache duration in seconds | `604800` |

### Images options (used in Administration Panel)
|    Option   | Description |Default|
|-------------|-------------|-------|
|`images.jpeg_quality`| Default JPEG quality | `85` |
|`images.png_compression`| Default PNG compression level | `6` |

### Backup options
|    Option   | Description |Default
|-------------|-------------|------|
|`backup.path`| Backups directory (`/backup/` by default) | `/backup/` |
|`backup.max_files`| Number of backup files to store on the server | `10` |

### Metadata options
|    Option   | Description |Default|
|-------------|-------------|-------|
|`metadata.set_generator`| Whether to expose `Formwork` in `<meta name="generator">` tag (the version is omitted). You can change the value in `site.yml` | `true` |

### Statistics options
|    Option   | Description |Default|
|-------------|-------------|-------|
|`statistics.enabled`| Whether to track views and unique visitors (`true` or `false`) | `true` |

### Admin options
|    Option   | Description |Default|
|-------------|-------------|-------|
|`admin.enabled`| Whether the Administration Panel is enabled | `true` |
|`admin.root`| The admin root. It can contain more than one level, e.g. `/my/administration/panel/`. | `/admin/` |
|`admin.lang`| The default admin language code | `en` |
|`admin.login_attempts`| Maximum number of failed login attempts | `10` |
|`admin.login_reset_time`| Number of seconds before login is available again after the maximum number of unsuccessful attempts | `300` |
|`admin.logout_redirect`| Whether to redirect to `login` screen or `home` after logout | `login` |
|`admin.session_timeout`| Number of minutes before session expires | `20` |
|`admin.avatar_size`| Avatar image size in pixels | `512` |

### All the system defaults
```yaml
charset: utf-8
date.format: m/d/Y
date.hour_format: 'h:i A'
date.timezone: UTC
date.week_starts: 0
languages.available: []
languages.default:
languages.http_preferred: false
content.path: /content/
content.extension: .md
files.allowed_extensions: [.jpg, .jpeg, .png, .gif, .svg, .pdf]
parsers.use_php_yaml: parse
templates.path: /templates/
templates.extension: .php
pages.index: index
pages.error: '404'
cache.enabled: false
cache.path: /cache/
cache.time: 604800
images.jpeg_quality: 85
images.png_compression: 6
backup.path: /backup/
backup.max_files: 10
metadata.set_generator: true
statistics.enabled: true
admin.enabled: true
admin.root: admin
admin.lang: en
admin.login_attempts: 10
admin.login_reset_time: 300
admin.logout_redirect: login
admin.session_timeout: 20
admin.avatar_size: 512
```

## Site options
| Option  | Description |Default|
|---------|-------------|-------|
|`title`| Site title | `Formwork` |
|`aliases`| List containing route aliases ([see below](#route-aliases)) | `{}` |
|`metadata`| List containing site metadata | [See below](#all-the-site-defaults) |

### Route aliases
Route aliases are useful when you need to add alternate routes to a page. For example if you want the route `/home/` redirect to the index page you’ll write:
```yaml
aliases:
  home: '/index/'
```

### All the site defaults
```yaml
title: Formwork
aliases: {}
metadata:
   charset: utf-8       # Same as `charset` system option
   author: null
   description: null
   generator: Formwork  # Only if `metadata.set_generator` is true
```