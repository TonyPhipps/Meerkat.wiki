The following information is intended to guide hunt efforts leveraging collected process information, backed by an analysis tool.

### Malicious use of administration tools

* Full command lines, filtered by system paths & program files

### Executables ran from uncommon/abnormal paths

* Path strings, blacklisting those that should never have executables in them

 _(example c:\windows\fonts\)_
* Path strings, blacklisting those starting with c:\users\
* Path strings, blacklisting those starting with an abnormal drive letter
* Path strings, blacklisting those containing "$" or "\\" or ".." or "%"

### Executables in userspace being ran as administrators

* Path strings and userid, whitelisting c:\windows and c:\program files

### Path Interception

* Path strings and process names, aggregated by process name

### Protection mechanisms not running

* System names, without HBSS & other protection processes running

### Randomly-generated filenames/paths

* Filenames and Shannon entropy scores
* Path strings and Shannon entropy scores

### Malicious process names attempting to blend in


* Filenames and Levenshtein score against system filenames
* Filenames and path strings, blacklisting common system filenames