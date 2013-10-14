## Introduction

The HTML5 History API is hugely important as it finally allows us to create stateful web sites.

This works by pushing or replacing _states_ via `history.pushState(data,title,url)` and `history.replaceState(data,title,url)` respectively.

- `data`: is a json object _(optional)_
- `title`: is the title of the state _(optional)_
- `url`: is the url of the state

Before the HTML5 History API we had to implement hacking workarounds such as transforming the traditional anchor in a url, into a stateful hash. Which caused and is still causing the web to break for search engines and javascript disabled users for websites which implement the hash workaround.

The HTML5 History API should provide us with a way forward, but it does still have its problems which libraries such as History.js attempt to resolve.


## Browser Implementations

### Adoption

The HTML5 History API adoption rate has been very quick by browser vendors. It is currently supported by the following browsers:

- Firefox 4+
- Google Chrome
- Internet Explorer 10+
- Safari 5+
- iOS 4

However, just because those browsers have implemented the HTML5 History API, the functionality of it is incoherent across all implementations. Which is a serious problem.


### Coherence

_Note: Each Yes/No should also be accompanied with the version which this happens in. As a few changes have occurred throughout the versions. Ideally, having an automated test suite to detect these differences would be the bomb, though some of these differences do require manual testing, alas an automatic test suite will really speed things up._

<table>
	<tr>
		<th></th>
		<th>Firefox</th>
		<th>Chrome</th>
		<th>Safari</th>
		<th>iOS</th>
		<th>Opera</th>
		<th>IE</th>
		<th>History.js</th>
	</tr>
	<tr>
		<th>Minimum Working Version</th>
		<td>4</td><!--Firefox-->
		<td>8</td><!--Chrome-->
		<td>5.0</td><!--Safari-->
		<td>4.3</td><!--iOS-->
		<td>11.5</td><!--Opera-->
		<td>10</td><!--IE-->
		<td>1.7</td><!--History.js-->
	</tr>
	<tr>
		<td>Supports <code>onpopstate</code></td>
		<td>4+</td><!--Firefox-->
		<td>8+</td><!--Chrome-->
		<td>5+</td><!--Safari-->
		<td>4.2+</td><!--iOS-->
		<td>11.5+</td><!--Opera-->
		<td>10+</td><!--IE-->
		<td><code>onstatechange</code></td><!--History.js-->
	</tr>
	<tr>
		<td>Supports <code>onhashchange</code></td>
		<td>3.6+</td><!--Firefox-->
		<td>1+</td><!--Chrome-->
		<td>5+</td><!--Safari-->
		<td>4.0+</td><!--iOS-->
		<td>8+</td><!--Opera-->
		<td>8+</td><!--IE-->
		<td><code>onanchorchange</code></td><!--History.js-->
	</tr>
	<tr>
		<td>Initial <code>onpopstate</code></td>
		<td>No</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>No</td><!--Opera-->
		<td>No</td><!--IE-->
		<td>No</td><!--History.js-->
	</tr>
	<tr>
		<td>Initial <code>onhashchange</code> without a hash in the url</td>
		<td>No</td><!--Firefox-->
		<td>No</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>No</td><!--Opera-->
		<td>No</td><!--IE-->
		<td>No</td><!--History.js-->
	</tr>
	<tr>
		<td>Initial <code>onhashchange</code> with a hash in the url</td>
		<td>No</td><!--Firefox-->
		<td>No</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>No</td><!--Opera-->
		<td>No</td><!--IE-->
		<td>No</td><!--History.js-->
	</tr>
	<tr>
		<td>Fires <code>onpopstate</code> with hash changes</td>
		<td>Yes</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>No</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Only on state changes</td><!--History.js-->
	</tr>
	<tr>
		<td>Fires <code>onhashchange</code> with hash changes</td>
		<td>Yes</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>Yes</td><!--Opera-->
		<td>Yes</td><!--IE-->
		<td>Only on anchor changes</td><!--History.js-->
	</tr>
	<tr>
		<td>States still set when busy</sup></td>
		<td>Yes</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>Yes</td><!--Safari-->
		<td>Yes</td><!--iOS-->
		<td>11.5+ (before hashes would fail to apply)</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Yes</td><!--History.js-->
	</tr>
	<tr>
		<td>States still fire when busy <sup><a href="https://bugs.webkit.org/show_bug.cgi?id=42940">report</a></sup></td>
		<td>Yes</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>5.1+</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>11.5+ (before hashes would fail to apply)</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Yes</td><!--History.js-->
	</tr>
	<tr>
		<td>Can replace a hashed url <sup><a href="https://bugs.webkit.org/show_bug.cgi?id=56249">report</a></sup></td>
		<td>Yes</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>5.1+</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>Yes</td><!--Opera-->
		<td>Yes</td><!--IE-->
		<td>Yes</td><!--History.js-->
	</tr>
	<tr>
		<td>Back buttons work with new states</td>
		<td>Yes</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>Yes</td><!--Safari-->
		<td>4.3+</td><!--iOS-->
		<td>Yes</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Yes</td><!--History.js-->
	</tr>
	<tr>
		<td>back/forward/bookmark/etc will trigger <code>onpopstate</code></td>
		<td>Yes</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>Yes</td><!--Safari-->
		<td>Yes</td><!--iOS-->
		<td>Yes</td><!--Opera-->
		<td>Yes</td><!--IE-->
		<td>Yes</td><!--History.js-->
	</tr>
	<tr>
		<td><code>pushState</code> and <code>replaceState</code> will trigger <code>onpopstate</code></td>
		<td>No</td><!--Firefox-->
		<td>No</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>No</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Yes</td><!--History.js-->
	</tr>
	<tr>
		<td><code>pushState</code> and <code>replaceState</code> will set <code>document.title</code></td>
		<td>No</td><!--Firefox-->
		<td>No</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>No</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Yes</td><!--History.js-->
	</tr>
	<tr>
		<td>State data persists when navigated away and back</td>
		<td>?</td><!--Firefox-->
		<td>One state only</td><!--Chrome-->
		<td>?</td><!--Safari-->
		<td>?</td><!--iOS-->
		<td>?</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Optional</td><!--History.js-->
	</tr>
	<tr>
		<td>Transparent HTML4 Fallback</td>
		<td>No</td><!--Firefox-->
		<td>No</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>No</td><!--Opera-->
		<td>No</td><!--IE-->
		<td>Optional</td><!--History.js-->
	</tr>
</table>


## Using It

### Basic Usage

The HTML5 History API in its most basic form is expected to be used like so

``` javascript
var myNewState = {
	data: {
		a: 1,
		b: 2
	},
	title: 'My New State',
	url: 'my-new-state.html'
};
history.pushState(myNewState.data, myNewState.title, myNewState.url);
window.onpopstate = function(event){
	console.log(event.state); // will be our state data, so myNewState.data
}
```

### Ajax Usage

Now say we want to ajaxify our entire website, we'll actually end up with a fair few lines of code as there are a lot of things we have to take into consideration. [Because of this, the code snippet and explanation for ajax usage has been abstracted from this article and you can find it by clicking here](https://gist.github.com/1145804)


## Problems & Solutions


### The Problems

Now that we have our entire website ajaxified, it should be a time for celebration. However, due to the incoherence of browser implementations we're going to quickly start discovering some problems.

Look back at the table before and think about how each of the different behaviours will affect our code snippet. The most obvious ones are:

- In Safari, iOS and Opera as we are loading in our content via AJAX the browser will fail to set and/or create our state history entries, making navigating our ajax website impossible
- In Google Chrome the initial page load will cause our content to load in twice

Which can you come up with? If you're starting to think the HTML5 History API isn't as feasible as you first thought, _if not entirely impossible_ to use natively - __then you'd be right.___


### The Solutions

Given those problems, what are the solutions? There are two:

1. Give up on the HTML5 History API and cry.
2. Code a series of hacks and workarounds to try and provide a coherant interface for the HTML5 History API

Luckily, fortunately, blissfully, someone figured the HTML5 History API was too darn important to give up on and decided to pursue option 2. The result is [Benjamin Lupton's](http://balupton.com) [History.js](https://github.com/browserstate/history.js) - so thankyou Benjamin!

[Click here to see the earlier ajax usage code snippet updated for History.js](https://gist.github.com/854622)

[Click here to try that updated code snippet with History.js on a real website](http://balupton.com)


## The Future

History.js is as stable as it gets right now. The future is with improved documentation, education, and extensions and frameworks surrounding it - such as integrations with other content management systems. They are all under active development by [Benjamin Lupton](http://balupton.com) but he can always do with your help. If you'd like to help in any way _(even if you're not sure how you can help out)_ then __please do__ get in contact with him - his details are in the footer :)

## The End

Here are the author's details if you'd like to get in touch - he LOVES feedback! So __please do__ get in touch.

### Benjamin Lupton

- Email: b@lupton.cc
- Skype: balupton
- [Website](http://balupton.com)
- [Twitter](http://twitter.com/balupton)
- [Google+](https://plus.google.com/117485112588440259770)

### Like it. Share it.

Sharing is by far the most valuable exercise you can do! Here are some pre-made tweets for you:

- The current state of the HTML5 History API across the different browsers, and why we need History.js - https://github.com/browserstate/history.js/wiki/The-State-of-the-HTML5-History-API
- The state of the HTML5 History API and why it isn't good enough - https://github.com/browserstate/history.js/wiki/The-State-of-the-HTML5-History-API

### Further Reading

- [The History.js Readme: Your guide to History.js](https://github.com/browserstate/history.js)
- [Intelligent State Handling: The evolution from hashes, to hashbangs to the HTML5 History API](https://github.com/browserstate/history.js/wiki/Intelligent-State-Handling)

### Licensing

Copyright 2011 [Benjamin Arthur Lupton](http://balupton.com)
Licensed under the [Attribution-ShareAlike 3.0 Australia (CC BY-SA 3.0)](http://creativecommons.org/licenses/by-sa/3.0/au/deed.en)