http://redstonedart.org/2014/10/14/how-to-deploy-your-redstone-app-on-heroku

http://blog.sethladd.com/2012/08/running-dart-in-cloud-with-heroku.html

https://github.com/igrigorik/heroku-buildpack-dart

/*<br/>
import: Create the client API using the RPC generator. <br/>
no need to use "pub global run rpc:generate"<br/>
just "pub run rpc:generate"<br/>
 */ <br/>
https://dart-lang.github.io/server/codelab/

**Routing requests based on URL patterns**

Use the route Pub package, and associate callbacks with URL patterns.

```
import 'dart:io';
import 'package:route/server.dart';
import 'package:route/url_pattern.dart';

// Pattern for all posts (plural).
final postsUrl = new UrlPattern(r'/posts\/?');

// Pattern for a single post('/post/24', for example).
final postUrl = new UrlPattern(r'/post/(\d+)\/?');

// Callback for all posts (plural).
servePosts(req) {
  req.response.write("All blog posts");
  req.response.close();
}

// Callback for a single post('/post/24', for example).
servePost(req) {
  var postId = postUrl.parse(req.uri.path)[0];
  req.response.write('Blog post $postId');
  req.response.close();
}

// Callback to handle illegal urls.
serveNotFound(req) {
  req.response.statusCode = HttpStatus.NOT_FOUND;
  req.response.write('Not found');
  req.response.close();
}

main() async {
  var server = await HttpServer.bind(InternetAddress.LOOPBACK_IP_V4, 8080);
  var router = new Router(server)
    // Associate callbacks with URLs.
    ..serve(postsUrl, method: 'GET').listen(servePosts)
    ..serve(postUrl, method: 'GET').listen(servePost)
    ..defaultStream.listen(serveNotFound);
}
```

https://www.ctl.io/developers/blog/post/could-server-side-dart-replace-nodejs/ <br/>
http://www.infoq.com/news/2013/04/blossom-dart-switch <br/>

https://dart-lang.github.io/server/ <br/>
https://dart-lang.github.io/server/server.html <br/>
https://dart-lang.github.io/server/google-cloud-platform/app-engine/api.html <br/>
http://news.dartlang.org/2014/11/dart-on-google-cloud-platform.html <br/>

http://web.archive.org/web/20151002194110/https://www.dartlang.org/docs/tutorials/httpserver/ <br/>
http://web.archive.org/web/20151002193948/https://www.dartlang.org/server/ <br/>
http://web.archive.org/web/20150801000000*/https://www.dartlang.org/docs/serverguide.html <br/>
http://web.archive.org/web/20150411184441/https://www.dartlang.org/docs/serverguide.html <br/>
http://web.archive.org/web/20150411184410/https://www.dartlang.org/docs/tutorials/httpserver/ <br/>
http://web.archive.org/web/20150403042419/https://www.dartlang.org/docs/dart-up-and-running/ch05.html <br/>

https://github.com/dart-lang/dart-samples/tree/master/dart_io_mini_samples