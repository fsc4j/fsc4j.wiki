These are the FSC4J 2019-12 commits:
```
d06b542fe2 Fix https://github.com/fsc4j/fsc4j/issues/18
7b4281c65a Revert switch to JDK13
d20b5e9d76 Check invs before and after mutator without effect clauses
950d167d2e Check invs when method that mutates this returns
8305cb537f Check invs at end of method that mutates this
a45b717751 Check class @invars
3af354777a Detect recursive package rep inv check
720364ac5d Detect recursive class rep inv check
b93d612cb1 Check package rep invs
6c0a0a968d Check class rep invs at start of methods that inspect or mutate this
2efa36dc5e Check class rep invs at start of nonprivate getters
03b6f16cc4 Check class rep invs at end of nonprivate ctor
39bdf0f821 Add course examples as test cases
f64afeeefa Fix https://github.com/fsc4j/fsc4j/issues/16
519b51b24b Proper refactoring support for method calls in @mutates_properties tags
4109bb3856 Support @mutates_properties | (...foos).bar()
5540665f2e Fix https://github.com/fsc4j/fsc4j/issues/15
eb4f7f1b3f Fix https://github.com/fsc4j/fsc4j/issues/6
c38b9829c1 Working on https://github.com/fsc4j/fsc4j/issues/6
c43f85cf66 Fix https://github.com/fsc4j/fsc4j/issues/5
4bccd4f6c6 Fix https://github.com/fsc4j/fsc4j/issues/14
5a04392ca7 Create DOM nodes for effects clauses
028ff5450a Perform visibility check on effect clauses
16a9529211 Support informal and formal part on same line
06e1b9d5be Parse and typecheck(*) effect clauses (@mutates and friends)
a240c1566c Perform visibity, side-effect-freedom checks on class, field @invar tags
50bff9f7e2 Add DOM nodes for class @invar tag formal parts
ae27e4ebe1 Prevent crash in type hierarchy builder due to lambda in class @invar
f948f2a874 Typecheck @invar tag formal parts in class docs
20d7e29bc3 Add DOM nodes for field @invar formal parts
8e9a248fbd Typecheck @invar formal parts in field docs
8e207d480d Parse @invar tag formal parts; typecheck same in method docs
b07c46b41d Extra test case for @throws and @may_throw
f82673daec Typecheck @throws and @may_throw clauses
a7c78fe04d Fix https://github.com/fsc4j/fsc4j/issues/12
bb6a01f317 Fix https://github.com/fsc4j/fsc4j/issues/13
df1f664c3d Fix https://github.com/fsc4j/fsc4j/issues/11
e0b6f862f3 Fix https://github.com/fsc4j/fsc4j/issues/10
381ae34855 Fix https://github.com/fsc4j/fsc4j/issues/9 (old exprs break inference)
f89018d7f3 Fixes multiline lambda bug https://github.com/fsc4j/fsc4j/issues/8
c13b9d9ff7 Fix https://github.com/fsc4j/fsc4j/issues/3
149878e565 Fix https://github.com/fsc4j/fsc4j/issues/4
281f420e1d Scanner: Reset Javadoc info in setSource
71f9e5e3ef Fixing overload postcondition clash WIP
c1b455a5c4 Avoid crashing when checking visibity/purity of broken specs
66e2fca721 Fix Rename on parameters
50ae5e4a9b 'old' should not reset modifiers or comments
d2af3f2493 Generate DOM nodes for formal parts
5992c82d78 Check visibility and absence of side effects
66f0ebc9c6 WIP Check for visibility and side-effects
7e4e30e71e Use the old expressions as the names for the synthetic local variables
bca36dfddf Debug: Hide synthetic variables
80cc41aa21 Postconditions: Improve debug line numbers
c0a47b1e9d Debugging: Show receiver when in constructor postcondition
04f00b48a5 Debugging: Show captured locals when inside lambda expression
a7f56f2e91 Allow a method body to mutate locals used by the postcondition
63918fdae2 Merge branch 's4jie2-simple' of https://github.com/btj/eclipse.jdt.core into s4jie2-simple
1fea53a649 Deal properly with comments inside formal parts
a7c25c1673 Constructors: Insert checks before super()/this()
be703c35dd Keep checking code out of method body
8a7a66f69e Fix crash in AST-to-DOM converter due to bad declarationSourceStart
8fab18af6b Fix crash when resolving 'old(E) == 0'
74eaff0c52 Check constructor postconditions
a19d2db9a8 Support results of any type
ef51c1f416 Introduce result variable
6dac5c536d Support int result
131478e3e5 Generate code for 'old' expressions
139f2e3ad4 Prevent crash in AST-to-DOM converter
7da471dd8b Parse 'old' expressions
f43b8ddb01 Check explicit return statements
2b3ee9ba89 Directly generate $post call instructions
1d70a7ddb6 Postconditions: basic run-time checks
926e57ad79 Checks postconditions (WIP)
7c7d9703db Generate postcondition lambda (WIP)
dcb79bf79c Keep compiler from crashing on misplaced @pre/post
79da576673 Support constructor preconditions (but: FIXME)
8d55f176c0 Attach precondition location to assert statements
cebe344d50 Generate assert statements for preconditions
c8b3cb2bb3 Insert precondition checking code
6e66a63963 Tests: separate -d per test; zap -d dir
19850ea457 Test output now checked automatically
3d909ab890 AST: Refactor spec info into separate object
dc484eaeb7 Typecheck preconditions
a8cd72ae07 Store @pre and @post expressions into the method AST
4f2b0c2944 Ignore tags other than 'pre', 'post'
47b727c4ad Deal with single-line Javadoc: /** @foo | baz */
5c5198fccb Support multiline formal parts
b8bd16cf36 Restart recovery after skipping Javadoc
272ceb33cb Ignore Javadoc during recovery
6ee7a01a5d Parsing the formal lines as boolean expressions
c551986969 Removed new scanner state variable
d022c454cd s4jie2 test suite
7e40eeb156 Add a script for generating the parser
df199a2933 f9121f1701 Scanner scans Javadoc formal lines
```
If two commit hashes are shown, the first one is the 2020-09 commit, and the second one is the 2019-12 commit.