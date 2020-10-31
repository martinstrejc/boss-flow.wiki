Changelog
Change logs and migration guides between versions.
1.3.1
Release Date: 2013-09-28
Maven: http://search.maven.org/#browse|161297757
IFlowPersister has been changed. Also restoring flow is available now.
Type Key Summa
ry
Assigne
e
Reporte
r
Priority Status Resoluti
on
Created Update
d
Due
BFLOW-
59
Add
IFlowCa
rter to
createSt
ateData
Martin
Strejc
Martin
Strejc
Clos
ed
Fixed Sep 28,
2013
Sep 28,
2013
BFLOW-
58
Remove
out of
the box
test
Martin
Strejc
Martin
Strejc
Clos
ed
Fixed Sep 28,
2013
Sep 28,
2013
BFLOW-
50
Add
more
paramet
ers to
initFlow
Martin
Strejc
Martin
Strejc
Clos
ed
Fixed Sep 24,
2013
Sep 28,
2013
BFLOW-
49
Complet
e
persister
tests
Martin
Strejc
Martin
Strejc
Clos
ed
Incompl
ete
Sep 24,
2013
Sep 28,
2013
BFLOW-
47
Add
persister
listeners
Martin
Strejc
Martin
Strejc
Clos
ed
Fixed Sep 23,
2013
Sep 28,
2013
BFLOW-
15
Restore
method
on
persister
Martin
Strejc
Martin
Strejc
Clos
ed
Fixed Apr 05,
2013
Sep 28,
2013
BFLOW-
8
Add
annotati
on
support
for
IFlowPer
sister
Martin
Strejc
Martin
Strejc
Clos
ed
Fixed Apr 05,
2013
Sep 28,
2013
1.3.0
Release Date: 2013-09-20
Maven: http://search.maven.org/#browse|161297726
Add argument and exceptions to listeners and annotated listeners. The state or transition parameter let the method know which state or transition
is processed by it. It is also possible to legally throw an exception of specified type instead of RuntimeException. All methods of listeners and
processors throw their specified exceptions as well.
Code Example
@FlowStateEvent
public void myStateListener(IFlowCarter<?> flowCarter, IFlowState state) throws
FlowStateListenerException {
...
}
@FlowTransitionEvent
public void myTransitionListener(IFlowCarter<?> flowCarter, IFlowTransition
transition) throws FlowTransitionListenerException {
...
}
Type Key Summa
ry
Assigne
e
Reporte
r
Priority Status Resoluti
on
Created Update
d
Due
BFLOW-
48
Wrong
docume
ntation
annotati
ons
Martin
Strejc
Martin
Strejc
Clos
ed
Fixed Sep 23,
2013
Sep 28,
2013
BFLOW-
46
Refactor
findMeth
odCandi
dates to
findMeth
odFlowC
andidate
s
Martin
Strejc
Martin
Strejc
Clos
ed
Fixed Sep 19,
2013
Sep 28,
2013
BFLOW-
45
Add
package
version
Martin
Strejc
Martin
Strejc
Clos
ed
Fixed Sep 19,
2013
Sep 28,
2013
BFLOW-
43
Split
exceptio
n types
at
transitio
ns and
listeners
Martin
Strejc
Martin
Strejc
Clos
ed
Fixed Aug 13,
2013
Sep 28,
2013
BFLOW-
37
Creating
state
data
doesn't
work
Martin
Strejc
Martin
Strejc
Clos
ed
Fixed Jul 01,
2013
Sep 28,
2013
BFLOW-
36
invokeD
efaultNe
xtTransit
ion
returns
incorrect
value
Martin
Strejc
Martin
Strejc
Clos
ed
Fixed May 26,
2013
Sep 28,
2013
BFLOW-
10
Add
state
and
Martin
Strejc
Martin
Strejc
Clos
ed
Fixed Apr 05,
2013
Sep 28,
2013
tansition
names
to
listeners
Older versions
If you are looking for changelog of older version, see Changelog 1.2.x.