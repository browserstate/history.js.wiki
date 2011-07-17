# The State of the HTML5 History API


## Introduction

The HTML5 History API is hugely important as it finally allows us to create stateful web sites.

This works by pushing or replacing _states_ via `history.pushState(data,title,url)` and `history.replaceState(data,title,url)` respectively.

- `data`: is a json object _(optional)_
- `title`: is the title of the state _(optional)_
- `url`: is the url of the state

Before the HTML5 History API we had to implement hacking workarounds such as transforming the traditional anchor in a url, into a stateful hash. Which caused and is still causing the web to break for search engines and javascript disabled users for websites which implement the hash workaround.

The HTML5 History API should provide us with a way forward, but it does still have it's problems which libraries such as History.js attempt to resolve.


## Browser Implementations

### Adoption

The HTML5 History API adoption rate has been very quick by browser vendors. It is currently supported by the following browsers:

- Firefox 4+
- Google Chrome
- Safari 5+
- iOS 4

However, just because those browsers have implemented the HTML5 History API, the functionality of it is incoherent across all implementations. Which is a serious problem.


### Coherence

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
		<td>5</td><!--Safari-->
		<td>4.3</td><!--iOS-->
		<td>None</td><!--Opera-->
		<td>None</td><!--IE-->
		<td>1.7</td><!--History.js-->
	</tr>
	<tr>
		<td>Supports <code>onpopstate</code></td>
		<td>4+</td><!--Firefox-->
		<td>8+</td><!--Chrome-->
		<td>5+</td><!--Safari-->
		<td>4.2+</td><!--iOS-->
		<td>11+</td><!--Opera-->
		<td>None</td><!--IE-->
		<td><code>onstatechange</code></td><!--History.js-->
	</tr>
	<tr>
		<td>Supports <code>onhashchange</code></td>
		<td>3.6+</td><!--Firefox-->
		<td>1+</td><!--Chrome-->
		<td>5+</td><!--Safari-->
		<td>4.0+</td><!--iOS-->
		<td>8+</td><!--Opera-->
		<td>None</td><!--IE-->
		<td><code>onanchorchange</code></td><!--History.js-->
	</tr>
	<tr>
		<td>Initial <code>onpopstate</code></td>
		<td>No</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>?</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>No</td><!--History.js-->
	</tr>
	<tr>
		<td>Initial <code>onhashchange</code></td>
		<td>No</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>?</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>No</td><!--History.js-->
	</tr>
	<tr>
		<td>Fires <code>onpopstate</code> with hash changes</td>
		<td>Yes</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>?</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Only on state changes</td><!--History.js-->
	</tr>
	<tr>
		<td>Fires <code>onhashchange</code> with hash changes</td>
		<td>Yes</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>?</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Only on anchor changes</td><!--History.js-->
	</tr>
	<tr>
		<td>States still set when busy <sup><a href="https://bugs.webkit.org/show_bug.cgi?id=42940">report</a></sup></td>
		<td>Yes</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>Yes</td><!--Safari-->
		<td>Yes</td><!--iOS-->
		<td>No</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Yes</td><!--History.js-->
	</tr>
	<tr>
		<td>State still fire when busy <sup><a href="https://bugs.webkit.org/show_bug.cgi?id=42940">report</a></sup></td>
		<td>Yes</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>No</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Yes</td><!--History.js-->
	</tr>
	<tr>
		<td>Can replace a hashed url <sup><a href="https://bugs.webkit.org/show_bug.cgi?id=56249">report</a></sup></td>
		<td>Yes</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>?</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Yes</td><!--History.js-->
	</tr>
	<tr>
		<td>Back buttons work with new states</td>
		<td>Yes</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>Yes</td><!--Safari-->
		<td>4.3+</td><!--iOS-->
		<td>?</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Yes</td><!--History.js-->
	</tr>
	<tr>
		<td>back/forward/bookmark/etc will trigger `onpopstate`</td>
		<td>Yes</td><!--Firefox-->
		<td>Yes</td><!--Chrome-->
		<td>Yes</td><!--Safari-->
		<td>Yes</td><!--iOS-->
		<td>?</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Yes</td><!--History.js-->
	</tr>
	<tr>
		<td>`pushState` and `replaceState` will trigger `onpopstate`</td>
		<td>No</td><!--Firefox-->
		<td>No</td><!--Chrome-->
		<td>No</td><!--Safari-->
		<td>No</td><!--iOS-->
		<td>?</td><!--Opera-->
		<td>?</td><!--IE-->
		<td>Yes</td><!--History.js-->
	</tr>
	<tr>
		<td>`pushState` and `replaceState` will set `document.title`</td>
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
		<td>?</td><!--IE-->
		<td>Optional</td><!--History.js-->
	</tr>
</table>