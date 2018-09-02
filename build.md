```
make install INSTALL_TOP=$HOME/apps/lua-env/root  
 
b@localhost [11:10:38 PM] [~/apps/lua-env/luarocks-3.0.0] 
-> % ./configure --prefix=$HOME/apps/lua-env/root --lua-version=5.3


luarocks install --local Lua-SDL2
luarocks install --local lpeg
luarocks install --local gear
luarocks install --local moses 1.6.1
luarocks install --local inspect
luarocks install --local i18n
luarocks install --local OrderedSet
luarocks install --local dkjson

eval `luarocks path`
````