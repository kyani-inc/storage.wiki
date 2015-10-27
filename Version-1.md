Unified key/value storage interface for several backing technologies.

- **Bolt** ([BoltDB](https://github.com/boltdb/bolt) backed store; production ready)
- **Memcached** ([Memcached](http://memcached.org/) backed store; production ready)
- **Redis** ([Redis](http://redis.io/) backed store; production ready)
- **S3** ([AWS S3](https://aws.amazon.com/s3/) backed store; production ready)
- **Folder** (local folder backed store; intended for dev)
- **Local** (application's memory backed store; intended for dev)

S3 content extension detection:

```go
func parseExt(a string) string {
	switch {
	case strings.Contains(a, "/json"):
		return ".json"
	case strings.Contains(a, "/html"):
		return ".html"
	case strings.Contains(a, "/jpeg"):
		return ".jpg"
	case strings.Contains(a, "/png"):
		return ".png"
	case strings.Contains(a, "/gif"):
		return ".gif"
	case strings.Contains(a, "/bmp"):
		return ".bmp"
	case strings.Contains(a, "/tiff"):
		return ".tiff"
	case strings.Contains(a, "/plain"):
		return ".txt"
	case strings.Contains(a, "/rtf"):
		return ".rtf"
	case strings.Contains(a, "/msword"):
		return ".doc"
	case strings.Contains(a, "/zip"):
		return ".zip"
	case strings.Contains(a, "/mpeg"):
		return ".mp4"
	case strings.Contains(a, "/pdf"):
		return ".pdf"
	case strings.Contains(a, "/stylesheet"):
		return ".css"
	case strings.Contains(a, "/javascript"):
		return ".js"
	default:
		return ""
	}
}
```