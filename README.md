<sub>~/yuuch · systems engineering / open source</sub>

# Hey, I'm Yuuch.

I build database engines. Mostly the parts between SQL and the hardware.

I spend a lot of time figuring out why a query is slow, where the CPU cycles went, and whether the data really needs to move.

Right now, I'm trying to answer one question:

**How fast can analytics get without moving data out of PostgreSQL?**

## 01 / What I'm building

<table>
<tr>
<td width="70%" valign="middle">
<h3><a href="https://github.com/yuuch/pg_yaap">pg_yaap</a></h3>
<p><em>Yet Another Analytic Processing</em></p>
<p>My attempt at building a modern analytical engine inside PostgreSQL — an independent optimizer, vectorized execution, and multi-process pipelines, directly on native heap tables.</p>
<p>No ETL. No columnar replicas. No storage changes.</p>
<p><a href="https://github.com/yuuch/pg_yaap">Source</a> · <a href="https://github.com/yuuch/pg_yaap#architecture">Architecture</a> · <a href="https://github.com/yuuch/pg_yaap#benchmarks">Benchmarks</a></p>
</td>
<td width="30%" align="center" valign="middle">
<a href="https://github.com/yuuch/pg_yaap"><img src="https://raw.githubusercontent.com/yuuch/pg_yaap/main/imgs/logo.png" width="180" alt="pg_yaap logo" /></a>
</td>
</tr>
</table>

<table>
<tr>
<td align="center" width="33%"><h2>50.80s</h2><sub>TPC-H SF100 · warm</sub></td>
<td align="center" width="33%"><h2>15.88×</h2><sub>vs. pg_duckdb · warm</sub></td>
<td align="center" width="33%"><h2>8.80s</h2><sub>TPC-H SF10 · M4 Pro</sub></td>
</tr>
</table>

<sub>Experimental project benchmarks on native PostgreSQL heap tables, with independently tuned configurations. SF100: 64 vCPUs, PostgreSQL 18.7. SF10: Apple M4 Pro, warm cache. <a href="https://github.com/yuuch/pg_yaap/tree/main/docs/benchmarks">Results & methodology</a>.</sub>


## 02 / Things I keep coming back to

```text
SQL → logical plan → physical plan → pipelines → CPU / memory / I/O
```

Query optimization, vectorized execution, parallel runtimes, memory layout, and storage I/O. I'm particularly interested in what happens when a clean abstraction meets actual hardware.

## 03 / Away from the query plan

I'm also curious about building small, useful products outside of database infrastructure and how coding agents change what one developer can build.

Still experimenting. Still learning. Still finding new bottlenecks.

---

<sub>Make it correct. Make it fast. Make it worth using.</sub>

