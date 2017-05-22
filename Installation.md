# Install from source

Install <code>npm</code> and <code>node.js</code>. Instructions can be found [here](http://sailsjs.org/#/getStarted?q=what-os-do-i-need).

Install <code>bower</code>, <code>gulp</code> and <code>sails</code> packages.
<pre>
$ npm install bower gulp sails -g
$ git clone https://github.com/pantsel/konga.git
$ cd konga
$ npm install
</pre>

After installation is finished
<pre>
$ node app.js // or $node app.js --prod for production
</pre>

Konga will be available at http://localhost:1337

# Install globaly with npm
<pre>
$ npm install -g konga
$ konga play
</pre>

Konga will be available at http://localhost:1337

# Install with Docker

<pre>
$ docker pull pantsel/konga
$ docker run -p 1337:1337 
             --link kong:kong
             --name konga
             -e "NODE_ENV=production" \ // or "development" | defaults to 'development'
             pantsel/konga
</pre>
Konga will be available at http://your-docker-server-host:1337