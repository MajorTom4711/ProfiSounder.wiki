# Configuration file (config.xml)

Before starting the application, the file "config.xml" located in the main application folder has to be configured according to your environment and needs. The file supplied in the release zip file is just for demonstration purposes (in fact, it shows my setup ;-)). Examples of configurations are given at the bottom of this page.

The general structure of the file is shown below:

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```