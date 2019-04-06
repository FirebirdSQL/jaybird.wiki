The roadmap below is only our estimates, significant changes may happen during development.

# Released versions

## Jaybird 3

Jaybird 3 is the current release branch (_Branch_3_0_). We will release new versions when needed.

Focus of Jaybird 3.0.x is bug fixes, but occasionally we will also introduce improvements that we think can't wait until Jaybird 4.

Currently we are planning to release Jaybird 3.0.6 in May 2019. See the Firebird tracker for [version 3.0.6](http://tracker.firebirdsql.org/browse/JDBC/fixforversion/10883) for details on the bugs to be fixed.

## Jaybird 2.3

Jaybird 2.3 has been renumbered to Jaybird 3 due to the large number of changes which might affect compatibility with previous versions of Jaybird. For details see Jaybird 3.

## Jaybird 2.2.x

Jaybird 2.2.x is the previous release branch (_Branch_2_2_). Jaybird 2.2.15 is the last release of Jaybird 2.2.x, and no future versions are planned.

# Planned versions

## Jaybird 3.1

The version initially announced as Jaybird 3.1 has been renumbered to Jaybird 4.

## Jaybird 4

The planning for Jaybird 4 is fluid. We plan to add support for the new Firebird 3.0 wire encryption (_[done](http://tracker.firebirdsql.org/browse/JDBC-415)_), and add support for new Firebird 4 features like `DECFLOAT`, extended precision for `DECIMAL`/`NUMERIC` and `WITH TIME ZONE` datatypes.

The first beta release for Jaybird 4 is expected in May or June 2019.

See the Firebird tracker for [version 4](http://tracker.firebirdsql.org/browse/JDBC/fixforversion/10441) for items currently planned. Note that presence on the list does not necessarily mean the change will actually make it into Jaybird 4.

## Jaybird 5

Jaybird 5 will focus on restructuring Jaybird to remove the dependency on JCA. Likely JCA support will be removed entirely, or at least refactored so it is not central to the Jaybird implementation.

See the Firebird tracker for [version 5](http://tracker.firebirdsql.org/browse/JDBC/fixforversion/10871) for items currently planned. Note that presence on the list does not necessarily mean the change will actually make it into Jaybird 5.