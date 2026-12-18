# CTC Traders - Technical Interface Specification

## Getting started

To preview or build the website, we can either use Batect, or the terminal. See the
respective sections below for requirements.

## Making changes

To make changes edit the source files in the `source` folder.

### Single page output

Although a single page of HTML is generated the markdown is spread across
multiple files to make it easier to manage. They can be found in
`source/documentation`.

A new markdown file isn't automatically included in the generated output. If we
add a new markdown file at the location `source/documentation/agile/scrum.md`,
the following snippet in `source/index.html.md.erb`, includes it in the
generated output.

```
<%= partial 'documentation/agile/scrum' %>
```

Including files manually like this lets us specify the position they appear in
the page.

### Multiple pages

To add a completely new page, create a file with a `.html.md` extension in the `/source` directory.

For example, `source/about.html.md` will be accessible on <http://localhost:4567/about.html>.

## Previewing

#### Option 1 - Using Docker (recommended)

To live preview:
```
./batect preview
```
The local URL and port where the files can be previewed will be output, this is normally http://localhost:4567.

NB The first time this is run it builds the Docker image and installs dependencies so may take 5 mins.
Subsequent runs will be much quicker.

#### Option 2 - Local install (Not recommended)

Requirements:
* [Ruby Version Manager][rbenv]
* [Node Version Manager][nodenv]

To live preview:
```
bundle install
bundle exec middleman serve
```
The local URL and port where the files can be previewed will be output, this is normally http://localhost:4567.

## Testing

Prior to running unit tests, please ensure that you have Ruby, Bundler and NodeJs installed locally to generate static files. Missing dependencies may cause the unit test suite to fail, even though the tests pass in Jenkins.

The required dependencies are:

Ruby 3.2.0
Bundler 2.4.1
Node.js (18.20.5 is configured in Jenkins at the time of writing)
Ruby can be installed using a version manager such as rbenv.

Once the dependencies are installed, run:

bundle install to install the required Ruby gems.
sbt test to execute the unit test suite.

### License

This code is open source software licensed under the [Apache 2.0 License]("http://www.apache.org/licenses/LICENSE-2.0.html").
