
- Install Geany
- Colorscheme 
	+ go to [monokai.conf](https://github.com/geany/geany-themes/blob/master/colorschemes/monokai.conf) and download the `.conf` file. Place it in the colorscheme folder where Geany is installed in your os. For linux ~/.config/geany/colorscheme
	+ Then go to `view` > `colorscheme`
- For compiling and running cpp
	+ for compile `F8`: `g++ -std=c++17 -Wshadow -Wall -o "%e" "%f" -O2 -Wno-unused-result` 
	+ for build `F9`: `g++ -std=c++17 -Wshadow -Wall -o "%e" "%f" -g -fsanitize=address -fsanitize=undefined -D_GLIBCXX_DEBUG`
- Auto Reload : turn on for reloading output files when its changed
	+ `Preferences` > `files.reload_clean_doc_on_file_change` turn it on