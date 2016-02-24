webView.stopLoading();
webView.loadData("", "text/html", "utf-8");
webView.destroy();


webView.loadUrl("about:blank");


HTML5 Video support
In order to support inline HTML5 video in your application you need to have hardware acceleration turned on. 