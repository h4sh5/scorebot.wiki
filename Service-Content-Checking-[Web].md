To setup service content checking, login to the django admin page on port 4000. (for example, open http://127.0.0.1:4000/admin)

## add service content

Click on "Service Content" under "Scorebot Grid Models", and there you can add a new service content.

The "Content Label" (or previously Content Type) is unused during the checking process. You can use this to label your content for ease of identification.

Content Data takes JSON input, with a quite particular format. Here's an example to check index.html for a wordpress page:

```json
{
	"urls":
	[
		{
			"keywords": ["Hello","Wordpress"],
			"size": 990,
			"url": "/index.html"
		}
	]
}
```

`size` is the size of the HTTP body (after the `\r\n\r\n` separator of the HTTP header). This is strict - any mismatch will make the content "invalid", and the status will turn yellow on the service.

The keywords will be matched to the website body (case sensitive). Any keyword not in the page will cause service to be in invalid state.

The code responsible for checking is in [Monitor/Jobs.py](https://github.com/h4sh5/scorebot/blob/version3.0/Monitors/Jobs.py), in the `verify_page` function (mostly).

Obviously, there can be more than one url checked per service. Simple add it to the JSON array, for example:

```json
{
	"urls":
	[
		{
			"keywords": ["Hello","Wordpress"],
			"size": 990,
			"url": "/index.html"
		},
		{
			"keywords": ["flag{secret_flag_1234}"],
			"size": 37,
			"url": "/flag.txt"
		}
	]
}
```

## attach content to service

To use a newly added content, you need to apply it on a service. When creating/editing a service, simply select your desired service content from the drop down menu of "Content", then SAVE your changes.

