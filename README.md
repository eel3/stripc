stripc
======

Strip comments, blank lines, etc.

License
-------

zlib License.

Target environments
-------------------

Unix-like environment.

Set up
------

Put `stripc` in a directory registered in PATH.

Usage
-----

Please check help message `stripc -h`

Example
-------

### Work with data set in a text file

    $ cat example.list
    # -*- coding: utf-8-unix -*-
    # vim:fileencoding=utf-8:ff=unix
    # @(#) An example data file for stripc(1) demo.
    
    # foo
    foo/111
    foo/222
    foo/333
    
    # bar
    bar/aaa     # TODO: Needs tuning
    bar/b#b
    bar/cc#
    
    # baz
     baz/xxx
    baz/yyy 
     baz/zzz 
    $
    $ # Default behavior: strip all comments.
    $ stripc example.list
    
    
    
    
    
    foo/111
    foo/222
    foo/333
    
    
    bar/aaa     
    bar/b#b
    bar/cc#
    
    
     baz/xxx
    baz/yyy 
     baz/zzz 
    $
    $ # -c: strip comment lines.
    $ stripc -c example.list
    
    foo/111
    foo/222
    foo/333
    
    bar/aaa     
    bar/b#b
    bar/cc#
    
     baz/xxx
    baz/yyy 
     baz/zzz 
    $
    $ # -b: strip blank lines.
    $ stripc -b -c example.list
    foo/111
    foo/222
    foo/333
    bar/aaa     
    bar/b#b
    bar/cc#
     baz/xxx
    baz/yyy 
     baz/zzz 
    $
    $ # -e: strip whitespace characters at the end of line.
    $ # -s: strip whitespace characters at the start of line.
    $ stripc -b -c example.list | while IFS= read -r i; do printf [%s]\\n "$i"; done
    [foo/111]
    [foo/222]
    [foo/333]
    [bar/aaa     ]
    [bar/b#b]
    [bar/cc#]
    [ baz/xxx]
    [baz/yyy ]
    [ baz/zzz ]
    $ stripc -b -c -e -s example.list | while IFS= read -r i; do printf [%s]\\n "$i"; done
    [foo/111]
    [foo/222]
    [foo/333]
    [bar/aaa]
    [bar/b#b]
    [bar/cc#]
    [baz/xxx]
    [baz/yyy]
    [baz/zzz]
    $ _

### Work with a configuration file.

    $ cat example.conf
    # -*- coding: utf-8-unix -*-
    # vim:fileencoding=utf-8:ff=unix
    # @(#) An example configuration file for stripc(1) demo.
    
    # foo
    foo_param_1 = 111   # => 111
    foo_param_2 = 2#2   # => 2#2
    foo_param_3 = 33#   # => 33#
    
    # bar
    bar_param_1 = 'aaa "aaa"'   # Single quote
    bar_param_2 = "bbb 'bbb'"   # Double quote
    bar_param_3 = "ccc\"ccc\n"  # Escape sequence
    
    # baz
    baz_param_1 = 'xx'xx"xx"
    baz_param_2 = "yyy"yyy
    baz_param_3 = zzz'zzz'
    $
    $ stripc -bces example.conf | while IFS= read -r i; do printf [%s]\\n "$i"; done
    [foo_param_1 = 111]
    [foo_param_2 = 2#2]
    [foo_param_3 = 33#]
    [bar_param_1 = 'aaa "aaa"']
    [bar_param_2 = "bbb 'bbb'"]
    [bar_param_3 = "ccc\"ccc\n"]
    [baz_param_1 = 'xx'xx"xx"]
    [baz_param_2 = "yyy"yyy]
    [baz_param_3 = zzz'zzz']
    $ _

### Experimentals

    $ cat example.conf
    # -*- coding: utf-8-unix -*-
    # vim:fileencoding=utf-8:ff=unix
    # @(#) An example configuration file for stripc(1) demo.
    
    # foo
    foo_param_1 = 111   # => 111
    foo_param_2 = 2#2   # => 2#2
    foo_param_3 = 33#   # => 33#
    
    # bar
    bar_param_1 = 'aaa "aaa"'   # Single quote
    bar_param_2 = "bbb 'bbb'"   # Double quote
    bar_param_3 = "ccc\"ccc\n"  # Escape sequence
    
    # baz
    baz_param_1 = 'xx'xx"xx"
    baz_param_2 = "yyy"yyy
    baz_param_3 = zzz'zzz'
    $
    $ cat example.conf | sed -e 's/#/;/g' -e 's/\\/`/g' -e 's/"/%/g' -e "s/'/$/g"
    ; -*- coding: utf-8-unix -*-
    ; vim:fileencoding=utf-8:ff=unix
    ; @(;) An example configuration file for stripc(1) demo.
    
    ; foo
    foo_param_1 = 111   ; => 111
    foo_param_2 = 2;2   ; => 2;2
    foo_param_3 = 33;   ; => 33;
    
    ; bar
    bar_param_1 = $aaa %aaa%$   ; Single quote
    bar_param_2 = %bbb $bbb$%   ; Double quote
    bar_param_3 = %ccc`%ccc`n%  ; Escape sequence
    
    ; baz
    baz_param_1 = $xx$xx%xx%
    baz_param_2 = %yyy%yyy
    baz_param_3 = zzz$zzz$
    $
    $ # -C <comment-delimiter>: set a comment delimiter (single character).
    $ # -E <escape-char>: set an escape character (single character).
    $ # -S <string-delimiters>: set string delimiters (one or more characters).
    $ cat example.conf |
    > sed -e 's/#/;/g' -e 's/\\/`/g' -e 's/"/%/g' -e "s/'/$/g" |
    > stripc -bces -C \; -E \` -S '%$' |
    > while IFS= read -r i; do printf [%s]\\n "$i"; done
    [foo_param_1 = 111]
    [foo_param_2 = 2;2]
    [foo_param_3 = 33;]
    [bar_param_1 = $aaa %aaa%$]
    [bar_param_2 = %bbb $bbb$%]
    [bar_param_3 = %ccc`%ccc`n%]
    [baz_param_1 = $xx$xx%xx%]
    [baz_param_2 = %yyy%yyy]
    [baz_param_3 = zzz$zzz$]
    $ _
