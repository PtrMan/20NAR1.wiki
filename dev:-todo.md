# TODO
* BUG procedural revision doesn't handle evidence counters correctly
* BUG mid decision making is broken because special case when using conf for neg goals is not implemented!
* add to shell:
  * verbose messages of derivations to user if enabled, so user can see derivations in shell
  * add command to enabled/disable verbose messages
  * run script which enables the verbose messages at the beginning of the shell


# TODO BIG

* _importance mid_ add a meta-rule based deriver engine<br />
  ex:<br />
  `<((<$a-->#b>,<#b-->$c>,<$a-->$c>)*DED) --> METARULE>. M` (note the M flag which indicates that it is a meta rule, sentence has special handling such as disabled inference, disabled forgetting, etc.<br />
  advantages:
  * meta rules are easy to modify
  * allows to quickly add rules on startup (loaded from a file such as `DEFAULTRULES.nal`)
  <br />
  disadvantages:<br />
  * interpretation of rules is slower than native code
  * more code
* _importance low_ implement compression based sequence compressor from my prototype in python
* _importance low_ use deriver in procedural deriver for a more "unified" design
