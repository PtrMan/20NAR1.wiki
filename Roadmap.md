A rough roadmap of the development:

* implement more handcrafted environments
* implement environment generator to test generality+genercity better
* add NLU channel
* write "logical induction" module which uses Sentences to store the truth+term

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
