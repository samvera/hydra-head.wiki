When integrating drop box into your app the easiest way is to integrate the Dropbox chooser widget.

There are instructions for the drop box chooser here: https://www.dropbox.com/developers/dropins/chooser/js

Sufia has an example instantiation here: https://github.com/projecthydra/sufia/blob/master/app/views/generic_files/upload/_dropbox_chooser.html.erb

Sufia processes the urls returned from dropbox here: https://github.com/projecthydra/sufia/blob/master/lib/sufia/files_controller_behavior.rb#L79-L90
