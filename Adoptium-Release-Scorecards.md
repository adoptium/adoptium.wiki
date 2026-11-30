### Scorecards for Past Releases

Scorecards are calculated in an automated way using Github and Adoptium API calls (as opposed to the manual tracking which used the manual launch of the pipeline as the starting time rather than when the tag was available in our GitHub mirror and manual tracking also discounted weekends).

Primary platforms target is to release within  **2 days**, Secondary platforms target is to release within **7 days**.

---

<details>
<summary> Retrospective 'Golf Score' - Compare & Track Progress Across All Releases</summary>

---

What does 'par' mean?  One definition is the amount taken as an average or norm, an accepted standard.  The targets we set for ourselves, 2 days and 7 days then are our average or norm that we are trying to beat.  _Total Days over Par_ is the sum of days past the target it took to complete the entire release, the smaller the number, the better.  _Total Days under Par_ is the sum of the days we were early to release platforms and versions ahead of the target for the release, the bigger, the better.  Combining the two, we can then create a succinct metric, 'Days Over minus Days Under' which, and just like a golf score where **the lower the number, the better we did**.

| Release | Total Products released | Total Days Over Par | Total Days Under Par | Golf Score (Days Over minus Days Under) | Avg Golf Score Per Product (lower numbers are better)|
| --- | ---- | --- | --- | --- | --- |
| Nov 2026 | 60 of 64 | 49 | 157 | -108 (best score) | -1.8 |
| Oct 2026 | parked at 56 of 64 | 78 | 117 | -39 | -0.696 |
| Sep 2026 | 10 | 24 | 5 | 19 | 1.9 |
| Aug 2026 | 63 | 136 | 51 | 85 | 1.349 |
| Jul 2026 | 62 | 154 | 29 | 125 | 2.016 |
| Apr 2026 | 63 | 270| 55 | 215 | 3.41 |
| Mar 2026 | -- | --| -- | -- | -- |
| Jan 2026 | 52 | 259| 77 | 182 | 3.5 |
| Oct 2025 | 57 | 277 | 49 | 228 | 4 |
| Sep 2025 |  11 | 26 | 8| 18 |1.636 |
| Jul 2025 |  57 | 174 | 62| 112  | 1.965 |
| Apr 2025 |  55 | 21 | 64| -43 |-1.279 |
| Mar 2025 | 10 | 4 | 19 | -15  | -1.5 |
| Jan 2025 | 58 | 7 | 90 | -83 | -1.431|
| Oct 2024 | 57 | 31 | 66 | -35 |-0.614 |
| Sep 2024 | 11 | 0 | 41 | -41 | -3.727 |
| Jul 2024 | 56 | 2 | 105 | -103 | -1.839|
| Apr 2024 | 54 | 2 | 101 | -99 | -1.833|
| Mar 2024 | 9 |  0 |  30 | -30  | -3.333|
| Jan 2024 |41 | 15 | 65 | -50 | -1.219|
| Oct 2023 |36 | 58 | 40 | 18 | 0.5 |
| Sep 2023 *OCTLAv4 adjustment  |7 | 1 | 13 | -12 |-1.714|
| Jul 2023 | 37 | 17 |  56 |  -39 |-1.054 |
| Apr 2023 | 39 | 4 | 55 | -51 | -1.307|
| Mar 2023 | 7| 0 | 27 | -27|-3.857 |
| Jan 2023 |41 | 13 | 49 | -36| -0.878|
| Oct 2022| 42 | 260 | 3| 257 (worst score)| 6.119|
| Jul 2022 |42 | 58 |60 | -2|-0.047|
| Apr 2022 | 42| 229 |13 |216 | 5.142|
| Jan 2022 | 41 | 181 | 30| 151|3.682 |

_Days Over minus Days Under_ measure, is a generalized measure of how a release went, consider it our 'golf score', the smaller the better.  Large positive numbers indicate that the release did not go smoothly.  Negative numbers indicate a smoother release period.  If the overall number becomes sufficiently small (an impressively negative number) consistently for several release periods, it may indicate that it is time to adjust the targets to be harder to achieve (instead of 2 days, move to 1 day, instead of 7 move to 5, and so forth).

</details>

---

<details><summary>November 2026</summary> 

Nov CSPU contains a fix for [Java4Shell](https://adoptium.net/news/2026/11/temurin-november-2026-cspu-java4shell/) .  The release began before Oct CPU closed, so we parked Oct release activities in favour of November.  We still have only one AIX node in the compliance project.  We also lost our s390x Linux nodes for a day as all Marist nodes were offline for maintenance.  JDK17 AIX is blocked, there is a challenge regarding a TCK test that has been put forth.  JDK21, JDK25, JDK27 aarch64_windows is blocked as there are no TC committers working on completing the compliance testing for those platforms at present (additionally, sounds like there are difficulties with the TC node configuration that complicates the completion).  All that to be said, we will have to park those 4 products until TC can move forward.     

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u514-ga| Wed Nov 11 22:53:17 UTC 2026 | Tue Nov 17 20:04:50 UTC 2026 |                -5 |
|        jdk8u514-b01_adopt| Tue Nov 17 21:14:27 UTC 2026 | Tue Nov 17 21:14:27 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    ppc64le|        linux |  11-19-2026 |               7/1 |        Yes |        jdk8u514-b01_adopt|
|      ppc64|          aix |  11-23-2026 |               7/5 |        Yes |        jdk8u514-b01_adopt|
|        x64|        linux |  11-24-2026 |               2/6 |         No |        jdk8u514-b01_adopt|
|        arm|        linux |  11-24-2026 |               7/6 |        Yes | jdk8u514-b01-aarch32-20261119_adopt|
|    aarch64|        linux |  11-24-2026 |               2/6 |         No |        jdk8u514-b01_adopt|
|        x64|          mac |  11-25-2026 |               2/7 |         No |        jdk8u514-b01_adopt|
|        x64| alpine-linux |  11-27-2026 |               7/9 |         No |        jdk8u514-b01_adopt|
|        x64|      windows |  11-29-2026 |              2/11 |         No |        jdk8u514-b01_adopt|

On-Time 3(37%)  Late: 5(62%)


---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|          jdk-11.0.33.1-ga| Wed Nov 11 22:38:15 UTC 2026 | Tue Nov 17 20:18:01 UTC 2026 |                -5 |
|     jdk-11.0.33.1+1_adopt| Tue Nov 17 21:07:29 UTC 2026 | Tue Nov 17 21:07:29 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|      s390x|        linux |  11-20-2026 |               7/2 |        Yes |     jdk-11.0.33.1+1_adopt|
|        x64|        linux |  11-20-2026 |               2/2 |        Yes |     jdk-11.0.33.1+1_adopt|
|        x64|          mac |  11-20-2026 |               2/2 |        Yes |     jdk-11.0.33.1+1_adopt|
|        x64| alpine-linux |  11-20-2026 |               7/2 |        Yes |     jdk-11.0.33.1+1_adopt|
|    aarch64|          mac |  11-20-2026 |               2/2 |        Yes |     jdk-11.0.33.1+1_adopt|
|      ppc64|          aix |  11-21-2026 |               7/3 |        Yes |     jdk-11.0.33.1+1_adopt|
|    ppc64le|        linux |  11-23-2026 |               7/5 |        Yes |     jdk-11.0.33.1+1_adopt|
|    aarch64|        linux |  11-23-2026 |               2/5 |         No |     jdk-11.0.33.1+1_adopt|
|        arm|        linux |  11-24-2026 |               7/6 |        Yes |     jdk-11.0.33.1+1_adopt|
|        x64|      windows |  11-27-2026 |               2/9 |         No |     jdk-11.0.33.1+1_adopt|

On-Time 8(80%)  Late: 2(20%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|          jdk-17.0.21.1-ga| Sun Nov 15 23:20:43 UTC 2026 | Sun Nov 15 23:54:58 UTC 2026 |                 0 |
|     jdk-17.0.21.1+2_adopt| Tue Nov 17 21:42:30 UTC 2026 | Tue Nov 17 21:42:31 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  11-18-2026 |               2/0 |        Yes |     jdk-17.0.21.1+2_adopt|
|        x64| alpine-linux |  11-19-2026 |               7/1 |        Yes |     jdk-17.0.21.1+2_adopt|
|    aarch64|          mac |  11-19-2026 |               2/1 |        Yes |     jdk-17.0.21.1+2_adopt|
|      s390x|        linux |  11-19-2026 |               7/1 |        Yes |     jdk-17.0.21.1+2_adopt|
|        x64|          mac |  11-19-2026 |               2/2 |        Yes |     jdk-17.0.21.1+2_adopt|
|    ppc64le|        linux |  11-20-2026 |               7/2 |        Yes |     jdk-17.0.21.1+2_adopt|
|        arm|        linux |  11-20-2026 |               7/2 |        Yes |     jdk-17.0.21.1+2_adopt|
|        x64|      windows |  11-20-2026 |               2/2 |        Yes |     jdk-17.0.21.1+2_adopt|
|    aarch64|        linux |  11-20-2026 |               2/3 |         No |     jdk-17.0.21.1+2_adopt|
|    riscv64|        linux |  11-21-2026 |               7/3 |        Yes |     jdk-17.0.21.1+2_adopt|

On-Time 9(90%)  Late: 1(10%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|          jdk-21.0.13.1-ga| Sun Nov 15 23:20:43 UTC 2026 | Sun Nov 15 23:54:58 UTC 2026 |                 0 |
|     jdk-21.0.13.1+2_adopt| Tue Nov 17 21:33:56 UTC 2026 | Tue Nov 17 21:33:57 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|          mac |  11-18-2026 |               2/0 |        Yes |     jdk-21.0.13.1+2_adopt|
|    ppc64le|        linux |  11-18-2026 |               7/0 |        Yes |     jdk-21.0.13.1+2_adopt|
|        x64|        linux |  11-18-2026 |               2/0 |        Yes |     jdk-21.0.13.1+2_adopt|
|      ppc64|          aix |  11-18-2026 |               7/1 |        Yes |     jdk-21.0.13.1+2_adopt|
|        x64| alpine-linux |  11-18-2026 |               7/1 |        Yes |     jdk-21.0.13.1+2_adopt|
|      s390x|        linux |  11-19-2026 |               7/1 |        Yes |     jdk-21.0.13.1+2_adopt|
|    aarch64| alpine-linux |  11-19-2026 |               7/1 |        Yes |     jdk-21.0.13.1+2_adopt|
|        x64|      windows |  11-20-2026 |               2/2 |        Yes |     jdk-21.0.13.1+2_adopt|
|    riscv64|        linux |  11-20-2026 |               7/2 |        Yes |     jdk-21.0.13.1+2_adopt|
|        x64|          mac |  11-20-2026 |               2/2 |        Yes |     jdk-21.0.13.1+2_adopt|
|    aarch64|        linux |  11-21-2026 |               2/3 |         No |     jdk-21.0.13.1+2_adopt|

On-Time 10(90%)  Late: 1(9%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|           jdk-25.0.5.1-ga| Sun Nov 15 23:20:43 UTC 2026 | Sun Nov 15 23:54:57 UTC 2026 |                 0 |
|      jdk-25.0.5.1+2_adopt| Tue Nov 17 21:39:04 UTC 2026 | Tue Nov 17 21:39:04 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|          mac |  11-18-2026 |               2/0 |        Yes |      jdk-25.0.5.1+2_adopt|
|        x64|        linux |  11-18-2026 |               2/0 |        Yes |      jdk-25.0.5.1+2_adopt|
|        x64| alpine-linux |  11-19-2026 |               7/1 |        Yes |      jdk-25.0.5.1+2_adopt|
|      s390x|        linux |  11-19-2026 |               7/1 |        Yes |      jdk-25.0.5.1+2_adopt|
|      ppc64|          aix |  11-19-2026 |               7/1 |        Yes |      jdk-25.0.5.1+2_adopt|
|    aarch64| alpine-linux |  11-19-2026 |               7/1 |        Yes |      jdk-25.0.5.1+2_adopt|
|    ppc64le|        linux |  11-19-2026 |               7/1 |        Yes |      jdk-25.0.5.1+2_adopt|
|        x64|      windows |  11-20-2026 |               2/2 |        Yes |      jdk-25.0.5.1+2_adopt|
|    aarch64|        linux |  11-20-2026 |               2/2 |        Yes |      jdk-25.0.5.1+2_adopt|
|        x64|          mac |  11-20-2026 |               2/2 |        Yes |      jdk-25.0.5.1+2_adopt|
|    riscv64|        linux |  11-24-2026 |               7/6 |        Yes |      jdk-25.0.5.1+2_adopt|

On-Time 11(100%)  Late: 0(0%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|           jdk-27.0.1.1-ga| Tue Oct 27 10:22:14 UTC 2026 | Tue Nov 17 17:57:13 UTC 2026 |               -21 |
|      jdk-27.0.1.1+4_adopt| Tue Nov 17 19:17:22 UTC 2026 | Tue Nov 17 19:17:22 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  11-18-2026 |               2/0 |        Yes |      jdk-27.0.1.1+4_adopt|
|        x64| alpine-linux |  11-18-2026 |               7/1 |        Yes |      jdk-27.0.1.1+4_adopt|
|    aarch64|          mac |  11-19-2026 |               2/1 |        Yes |      jdk-27.0.1.1+4_adopt|
|    ppc64le|        linux |  11-19-2026 |               7/2 |        Yes |      jdk-27.0.1.1+4_adopt|
|    aarch64| alpine-linux |  11-20-2026 |               7/2 |        Yes |      jdk-27.0.1.1+4_adopt|
|      s390x|        linux |  11-20-2026 |               7/2 |        Yes |      jdk-27.0.1.1+4_adopt|
|    riscv64|        linux |  11-23-2026 |               7/5 |        Yes |      jdk-27.0.1.1+4_adopt|
|    aarch64|        linux |  11-23-2026 |               2/5 |         No |      jdk-27.0.1.1+4_adopt|
|      ppc64|          aix |  11-24-2026 |               7/6 |        Yes |      jdk-27.0.1.1+4_adopt|
|        x64|      windows |  11-30-2026 |              2/12 |         No |      jdk-27.0.1.1+4_adopt|

On-Time 8(80%)  Late: 2(20%)

</details>

<details><summary>October 2026</summary>

Pipelines were automatically launched Oct 20-21st, however, due to [eMudhra Intermediate CA Compromise](https://emudhra.we-have-a-problem.com/), we aborted those, created a patch to address the compromise and relaunch the pipelines.  This introduced a delay of a day or two in our delivery targets, but was critically important to include.  JDK 8 and JDK 11 tags expected to be much later than the other versions, as of Oct 27th, still not available.  GA tags for JDK 8 and JDK 11 were committed on Nov 4, 2026, so we will use that date as the point in time that the 'ga tags' became available (despite us launching pipelines ahead of that date in the hopes that the weekend tags were going to become the ga tags).  At the start of the release, we were surprised by the sudden loss of AIX capacity in the compliance project, leaving us fully blocked on releasing that platform.  As we sought replacement infrastructure, we decided to transfer a public node into the private repo to unblock AIX.  We did not complete the Oct release before the Nov CSPU started, so we stopped releasing Oct binaries in favour of Nov binaries.

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u512-ga| Sat Oct 31 21:11:31 UTC 2026 | Wed Nov  4 01:11:29 UTC 2026 |                -3 |
|        jdk8u512-b09_adopt| Sat Oct 31 22:14:24 UTC 2026 | Sat Oct 31 22:14:24 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    ppc64le|        linux |  11-04-2026 |               7/0 |        Yes |        jdk8u512-b09_adopt|
|        x64|      windows |  11-05-2026 |               2/1 |        Yes |        jdk8u512-b09_adopt|
|        x64|        linux |  11-05-2026 |               2/1 |        Yes |        jdk8u512-b09_adopt|
|    aarch64|        linux |  11-06-2026 |               2/2 |        Yes |        jdk8u512-b09_adopt|
|        x64| alpine-linux |  11-06-2026 |               7/2 |        Yes |        jdk8u512-b09_adopt|
|        arm|        linux |  11-10-2026 |               7/7 |        Yes | jdk8u512-b09-aarch32-20261106_adopt|
|        x64|          mac |  11-12-2026 |               2/8 |         No |        jdk8u512-b09_adopt|


On-Time 6(86%)  Late: 1(14%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-11.0.33-ga| Sat Oct 31 19:09:01 UTC 2026 | Wed Nov  4 01:12:44 UTC 2026 |                -3 |
|      jdk-11.0.33+10_adopt| Sat Oct 31 20:07:47 UTC 2026 | Sat Oct 31 20:07:47 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    ppc64le|        linux |  11-04-2026 |               7/0 |        Yes |      jdk-11.0.33+10_adopt|
|      s390x|        linux |  11-04-2026 |               7/0 |        Yes |      jdk-11.0.33+10_adopt|
|        arm|        linux |  11-04-2026 |               7/0 |        Yes |      jdk-11.0.33+10_adopt|
|        x64|        linux |  11-05-2026 |               2/1 |        Yes |      jdk-11.0.33+10_adopt|
|        x64|          mac |  11-05-2026 |               2/1 |        Yes |      jdk-11.0.33+10_adopt|
|    aarch64|          mac |  11-05-2026 |               2/1 |        Yes |      jdk-11.0.33+10_adopt|
|        x64| alpine-linux |  11-06-2026 |               7/2 |        Yes |      jdk-11.0.33+10_adopt|
|    aarch64|        linux |  11-06-2026 |               2/2 |        Yes |      jdk-11.0.33+10_adopt|
|        x64|      windows |  11-09-2026 |               2/5 |         No |      jdk-11.0.33+10_adopt|

On-Time 8(89%)  Late: 1(11%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-17.0.21-ga| Tue Oct 20 05:15:06 UTC 2026 | Tue Oct 20 13:17:45 UTC 2026 |                 0 |
|       jdk-17.0.21+9_adopt| Tue Oct 20 22:42:49 UTC 2026 | Tue Oct 20 22:42:50 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  10-22-2026 |               2/1 |        Yes |       jdk-17.0.21+9_adopt|
|    aarch64|          mac |  10-22-2026 |               2/1 |        Yes |       jdk-17.0.21+9_adopt|
|        x64| alpine-linux |  10-26-2026 |               7/5 |        Yes |       jdk-17.0.21+9_adopt|
|    aarch64|        linux |  10-26-2026 |               2/5 |         No |       jdk-17.0.21+9_adopt|
|        arm|        linux |  10-26-2026 |               7/5 |        Yes |       jdk-17.0.21+9_adopt|
|    ppc64le|        linux |  10-26-2026 |               7/5 |        Yes |       jdk-17.0.21+9_adopt|
|      s390x|        linux |  10-27-2026 |               7/6 |        Yes |       jdk-17.0.21+9_adopt|
|        x64|          mac |  10-28-2026 |               2/7 |         No |       jdk-17.0.21+9_adopt|
|    riscv64|        linux |  11-02-2026 |              7/12 |         No |       jdk-17.0.21+9_adopt|
|        x64|      windows |  11-03-2026 |              2/13 |         No |       jdk-17.0.21+9_adopt|

On-Time 6(60%)  Late: 4(40%)


---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-21.0.13-ga| Mon Oct 19 12:10:20 UTC 2026 | Tue Oct 20 13:17:45 UTC 2026 |                -1 |
|       jdk-21.0.13+9_adopt| Tue Oct 20 22:09:55 UTC 2026 | Tue Oct 20 22:09:55 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|          mac |  10-22-2026 |               2/1 |        Yes |       jdk-21.0.13+9_adopt|
|        x64| alpine-linux |  10-22-2026 |               7/1 |        Yes |       jdk-21.0.13+9_adopt|
|    ppc64le|        linux |  10-22-2026 |               7/1 |        Yes |       jdk-21.0.13+9_adopt|
|        x64|        linux |  10-22-2026 |               2/1 |        Yes |       jdk-21.0.13+9_adopt|
|    aarch64|        linux |  10-23-2026 |               2/2 |        Yes |       jdk-21.0.13+9_adopt|
|        x64|          mac |  10-23-2026 |               2/2 |        Yes |       jdk-21.0.13+9_adopt|
|    aarch64| alpine-linux |  10-23-2026 |               7/2 |        Yes |       jdk-21.0.13+9_adopt|
|      s390x|        linux |  10-23-2026 |               7/2 |        Yes |       jdk-21.0.13+9_adopt|
|    riscv64|        linux |  10-29-2026 |               7/8 |         No |       jdk-21.0.13+9_adopt|
|        x64|      windows |  10-29-2026 |               2/8 |         No |       jdk-21.0.13+9_adopt|
|      ppc64|          aix |  11-13-2026 |              7/23 |         No |       jdk-21.0.13+9_adopt|

On-Time 8(72%)  Late: 3(27%)


---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-25.0.5-ga| Mon Oct 19 12:10:20 UTC 2026 | Tue Oct 20 13:17:46 UTC 2026 |                -1 |
|        jdk-25.0.5+8_adopt| Tue Oct 20 20:45:53 UTC 2026 | Tue Oct 20 20:45:53 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|          mac |  10-22-2026 |               2/1 |        Yes |        jdk-25.0.5+8_adopt|
|        x64|        linux |  10-22-2026 |               2/1 |        Yes |        jdk-25.0.5+8_adopt|
|        x64| alpine-linux |  10-22-2026 |               7/1 |        Yes |        jdk-25.0.5+8_adopt|
|    aarch64|        linux |  10-23-2026 |               2/2 |        Yes |        jdk-25.0.5+8_adopt|
|      s390x|        linux |  10-23-2026 |               7/2 |        Yes |        jdk-25.0.5+8_adopt|
|        x64|          mac |  10-23-2026 |               2/2 |        Yes |        jdk-25.0.5+8_adopt|
|    ppc64le|        linux |  10-24-2026 |               7/3 |        Yes |        jdk-25.0.5+8_adopt|
|        x64|      windows |  10-26-2026 |               2/5 |         No |        jdk-25.0.5+8_adopt|
|    aarch64| alpine-linux |  10-26-2026 |               7/5 |        Yes |        jdk-25.0.5+8_adopt|
|    riscv64|        linux |  10-29-2026 |               7/8 |         No |        jdk-25.0.5+8_adopt|

On-Time 8(80%)  Late: 2(20%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|         jdk-27.0.1.0.2-ga| Wed Oct 21 20:16:31 UTC 2026 | Thu Oct 22 19:29:14 UTC 2026 |                 0 |
|    jdk-27.0.1.0.2+1_adopt| Fri Oct 23 18:03:37 UTC 2026 | Fri Oct 23 18:03:37 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|          mac |  10-24-2026 |               2/0 |        Yes |    jdk-27.0.1.0.2+1_adopt|
|        x64|        linux |  10-24-2026 |               2/0 |        Yes |    jdk-27.0.1.0.2+1_adopt|
|        x64| alpine-linux |  10-24-2026 |               7/0 |        Yes |    jdk-27.0.1.0.2+1_adopt|
|    aarch64| alpine-linux |  10-26-2026 |               7/2 |        Yes |    jdk-27.0.1.0.2+1_adopt|
|    ppc64le|        linux |  10-27-2026 |               7/3 |        Yes |    jdk-27.0.1.0.2+1_adopt|
|      s390x|        linux |  10-27-2026 |               7/3 |        Yes |    jdk-27.0.1.0.2+1_adopt|
|    aarch64|        linux |  10-28-2026 |               2/4 |         No |    jdk-27.0.1.0.2+1_adopt|
|    riscv64|        linux |  11-02-2026 |               7/9 |         No |    jdk-27.0.1.0.2+1_adopt|
|        x64|      windows |  11-09-2026 |              2/16 |         No |    jdk-27.0.1.0.2+1_adopt|

On-Time 6(67%)  Late: 3(33%)


</details>

<details><summary>September 2026</summary>

This is the JDK 27 feature release. As with all feature releases, we do not have early access to TCK material.  We can typically only launch our pipelines once the TCK material is downloaded and available to the Temurin Compliance project, so that should be taken into account.  Windows aarch64 was not included as part of this release due to issues/failures in the Temurin-Compliance project.

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|                 jdk-27-ga| Wed Aug 19 14:06:10 UTC 2026 | Wed Sep 16 10:51:36 UTC 2026 |               -27 |
|           jdk-27+35_adopt| Fri Sep 25 12:21:28 UTC 2026 | Fri Sep 25 12:21:28 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64| alpine-linux |  09-21-2026 |              7/5 |        Yes |           jdk-27+35_adopt|
|        x64| alpine-linux |  09-21-2026 |              7/5 |        Yes |           jdk-27+35_adopt|
|        x64|        linux |  09-22-2026 |              2/6 |         No |           jdk-27+35_adopt|
|    aarch64|        linux |  09-22-2026 |              2/6 |         No |           jdk-27+35_adopt|
|    aarch64|          mac |  09-22-2026 |              2/6 |         No |           jdk-27+35_adopt|
|      s390x|        linux |  09-22-2026 |              7/6 |        Yes |           jdk-27+35_adopt|
|    riscv64|        linux |  09-23-2026 |              7/7 |        Yes |           jdk-27+35_adopt|
|    ppc64le|        linux |  09-24-2026 |              7/9 |         No |           jdk-27+35_adopt|
|      ppc64|          aix |  09-24-2026 |              7/9 |         No |           jdk-27+35_adopt|
|        x64|      windows |  09-25-2026 |              2/10 |        No |           jdk-27+35_adopt|
|   aarch64 |      windows | tbd |              7/tbd |               No |           jdk-27+35_adopt|

On-Time 4(40%)  Late: 6(60%)

</details>

<details><summary>August 2026</summary>

This is the first CSPU we have delivered (as the upstream project moves to monthly security patches).  Since our mirror scripts are not yet updated, pipelines were launched manually after manually creating release branches and associated tags.  JDK8 arm_linux tags dropped much later than the other tags (as its coming from a different repo). This affects how quickly we can release containers.  We will remove that platform from the 'latest' in order to unblock future releases from such delays.

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u504-ga| Mon Aug 10 15:49:49 UTC 2026 | Wed Aug 19 00:27:44 UTC 2026 |                -8 |
|        jdk8u504-b01_adopt| Wed Aug 19 14:47:47 UTC 2026 | Wed Aug 19 14:47:47 UTC 2026 |                 0 |


|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u504-ga| Mon Aug 10 15:49:49 UTC 2026 | Wed Aug 19 00:27:44 UTC 2026 |                -8 |
|        jdk8u504-b01_adopt| Wed Aug 19 14:47:47 UTC 2026 | Wed Aug 19 14:47:47 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  08-25-2026 |               2/5 |         No |        jdk8u504-b01_adopt|
|    aarch64|        linux |  08-26-2026 |               2/6 |         No |        jdk8u504-b01_adopt|
|        x64|      windows |  08-26-2026 |               2/6 |         No |        jdk8u504-b01_adopt|
|        x64|          mac |  08-26-2026 |               2/6 |         No |        jdk8u504-b01_adopt|
|      ppc64|          aix |  08-27-2026 |               7/7 |        Yes |        jdk8u504-b01_adopt|
|        x64| alpine-linux |  08-31-2026 |              7/11 |         No |        jdk8u504-b01_adopt|
|    ppc64le|        linux |  08-31-2026 |              7/11 |         No |        jdk8u504-b01_adopt|
|        x64| alpine-linux |  08-31-2026 |              7/11 |         No |        jdk8u504-b01_adopt|
|    ppc64le|        linux |  08-31-2026 |              7/11 |         No |        jdk8u504-b01_adopt|
|        arm|        linux |  09-02-2026 |               7/6 |        Yes | jdk8u504-b01-aarch32-20260819_adopt|

On-Time 2(22%)  Late: 7(78%)


---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|          jdk-11.0.32.1-ga| Mon Aug 10 15:56:35 UTC 2026 | Wed Aug 19 00:24:19 UTC 2026 |                -8 |
|     jdk-11.0.32.1+1_adopt| Wed Aug 19 01:20:00 UTC 2026 | Wed Aug 19 01:20:50 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  08-24-2026 |               2/5 |         No |     jdk-11.0.32.1+1_adopt|
|    aarch64|        linux |  08-24-2026 |               2/5 |         No |     jdk-11.0.32.1+1_adopt|
|    aarch64|          mac |  08-25-2026 |               2/6 |         No |     jdk-11.0.32.1+1_adopt|
|        x64|          mac |  08-25-2026 |               2/6 |         No |     jdk-11.0.32.1+1_adopt|
|        x64|      windows |  08-26-2026 |               2/7 |         No |     jdk-11.0.32.1+1_adopt|
|        arm|        linux |  08-27-2026 |               7/8 |         No |     jdk-11.0.32.1+1_adopt|
|        x64| alpine-linux |  08-27-2026 |               7/8 |         No |     jdk-11.0.32.1+1_adopt|
|    ppc64le|        linux |  08-31-2026 |              7/12 |         No |     jdk-11.0.32.1+1_adopt|
|      s390x|        linux |  09-01-2026 |              7/13 |         No |     jdk-11.0.32.1+1_adopt|

On-Time 0(0%)  Late: 10(100%)


---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|          jdk-17.0.20.1-ga| Fri Aug  7 11:31:50 UTC 2026 | Fri Aug  7 11:41:34 UTC 2026 |                 0 |
|     jdk-17.0.20.1+1_adopt| Tue Aug 18 17:58:39 UTC 2026 | Tue Aug 18 17:59:29 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64| alpine-linux |  08-19-2026 |               7/0 |        Yes |     jdk-17.0.20.1+1_adopt|
|        x64|          mac |  08-19-2026 |               2/1 |        Yes |     jdk-17.0.20.1+1_adopt|
|        x64|        linux |  08-21-2026 |               2/2 |        Yes |     jdk-17.0.20.1+1_adopt|
|    aarch64|          mac |  08-21-2026 |               2/2 |        Yes |     jdk-17.0.20.1+1_adopt|
|    aarch64|        linux |  08-24-2026 |               2/5 |         No |     jdk-17.0.20.1+1_adopt|
|        x64|      windows |  08-24-2026 |               2/5 |         No |     jdk-17.0.20.1+1_adopt|
|        arm|        linux |  08-26-2026 |               7/7 |        Yes |     jdk-17.0.20.1+1_adopt|
|      s390x|        linux |  08-26-2026 |               7/7 |        Yes |     jdk-17.0.20.1+1_adopt|
|      ppc64|          aix |  08-26-2026 |               7/7 |        Yes |     jdk-17.0.20.1+1_adopt|
|    ppc64le|        linux |  08-26-2026 |               7/7 |        Yes |     jdk-17.0.20.1+1_adopt|
|    riscv64|        linux |  09-01-2026 |              7/13 |         No |     jdk-17.0.20.1+1_adopt|

On-Time 8(72%)  Late: 3(27%)


---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|          jdk-21.0.12.1-ga| Fri Aug  7 11:31:48 UTC 2026 | Fri Aug  7 11:41:34 UTC 2026 |                 0 |
|     jdk-21.0.12.1+1_adopt| Tue Aug 18 17:23:33 UTC 2026 | Tue Aug 18 17:24:24 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|          mac |  08-19-2026 |               2/0 |        Yes |     jdk-21.0.12.1+1_adopt|
|        x64|          mac |  08-19-2026 |               2/0 |        Yes |     jdk-21.0.12.1+1_adopt|
|        x64| alpine-linux |  08-19-2026 |               7/0 |        Yes |     jdk-21.0.12.1+1_adopt|
|        x64|        linux |  08-19-2026 |               2/0 |        Yes |     jdk-21.0.12.1+1_adopt|
|    aarch64| alpine-linux |  08-19-2026 |               7/0 |        Yes |     jdk-21.0.12.1+1_adopt|
|        x64|      windows |  08-21-2026 |               2/2 |        Yes |     jdk-21.0.12.1+1_adopt|
|    aarch64|        linux |  08-21-2026 |               2/2 |        Yes |     jdk-21.0.12.1+1_adopt|
|    ppc64le|        linux |  08-25-2026 |               7/6 |        Yes |     jdk-21.0.12.1+1_adopt|
|      ppc64|          aix |  08-25-2026 |               7/6 |        Yes |     jdk-21.0.12.1+1_adopt|
|      s390x|        linux |  08-25-2026 |               7/6 |        Yes |     jdk-21.0.12.1+1_adopt|
|    aarch64|      windows |  08-25-2026 |               7/6 |        Yes |     jdk-21.0.12.1+1_adopt|
|    riscv64|        linux |  08-25-2026 |               7/6 |        Yes |     jdk-21.0.12.1+1_adopt|

On-Time 12(100%)  Late: 0(0%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|           jdk-25.0.4.1-ga| Fri Aug  7 11:31:46 UTC 2026 | Fri Aug  7 11:41:34 UTC 2026 |                 0 |
|      jdk-25.0.4.1+1_adopt| Tue Aug 18 17:52:40 UTC 2026 | Tue Aug 18 17:53:16 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64| alpine-linux |  08-19-2026 |               7/0 |        Yes |      jdk-25.0.4.1+1_adopt|
|        x64|          mac |  08-19-2026 |               2/1 |        Yes |      jdk-25.0.4.1+1_adopt|
|    aarch64| alpine-linux |  08-20-2026 |               7/1 |        Yes |      jdk-25.0.4.1+1_adopt|
|        x64|      windows |  08-21-2026 |               2/2 |        Yes |      jdk-25.0.4.1+1_adopt|
|        x64|        linux |  08-21-2026 |               2/2 |        Yes |      jdk-25.0.4.1+1_adopt|
|    aarch64|        linux |  08-21-2026 |               2/2 |        Yes |      jdk-25.0.4.1+1_adopt|
|    aarch64|          mac |  08-21-2026 |               2/2 |        Yes |      jdk-25.0.4.1+1_adopt|
|      s390x|        linux |  08-25-2026 |               7/6 |        Yes |      jdk-25.0.4.1+1_adopt|
|      ppc64|          aix |  08-25-2026 |               7/6 |        Yes |      jdk-25.0.4.1+1_adopt|
|    riscv64|        linux |  08-25-2026 |               7/6 |        Yes |      jdk-25.0.4.1+1_adopt|
|    ppc64le|        linux |  08-25-2026 |               7/6 |        Yes |      jdk-25.0.4.1+1_adopt|

On-Time 11(100%)  Late: 0(0%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|           jdk-26.0.2.1-ga| Wed Jul 15 16:36:40 UTC 2026 | Tue Aug 18 22:54:24 UTC 2026 |               -34 |
|      jdk-26.0.2.1+1_adopt| Tue Aug 18 23:30:13 UTC 2026 | Tue Aug 18 23:30:14 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  08-25-2026 |               2/6 |         No |      jdk-26.0.2.1+1_adopt|
|        x64|          mac |  08-27-2026 |               2/8 |         No |      jdk-26.0.2.1+1_adopt|
|    aarch64|        linux |  08-27-2026 |               2/8 |         No |      jdk-26.0.2.1+1_adopt|
|    aarch64|          mac |  08-27-2026 |               2/8 |         No |      jdk-26.0.2.1+1_adopt|
|        x64|      windows |  08-28-2026 |               2/9 |         No |      jdk-26.0.2.1+1_adopt|
|        x64| alpine-linux |  08-31-2026 |              7/12 |         No |      jdk-26.0.2.1+1_adopt|
|      s390x|        linux |  08-31-2026 |              7/12 |         No |      jdk-26.0.2.1+1_adopt|
|      ppc64|          aix |  08-31-2026 |              7/12 |         No |      jdk-26.0.2.1+1_adopt|
|    riscv64|        linux |  08-31-2026 |              7/12 |         No |      jdk-26.0.2.1+1_adopt|
|    ppc64le|        linux |  08-31-2026 |              7/12 |         No |      jdk-26.0.2.1+1_adopt|
|    aarch64| alpine-linux |  09-01-2026 |              7/13 |         No |      jdk-26.0.2.1+1_adopt|

On-Time 0(0%)  Late: 11(100%)


</details>

<details><summary>July 2026</summary>

Improvement over April 2026 release efforts.  Jenkins server remained stable, no build pipelines needed to be rerun.  More platforms delivered within the target 2 and 7 day windows.  JDK 8 arm linux was not published as part of this release (as not passing all TC tests required to publish).

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u502-ga| Thu Jul 16 13:42:58 UTC 2026 | Tue Jul 21 20:30:53 UTC 2026 |                -5 |
|        jdk8u502-b07_adopt| Tue Jul 21 21:14:15 UTC 2026 | Tue Jul 21 21:14:15 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  07-31-2026 |               2/9 |         No |        jdk8u502-b07_adopt|
|        x64| alpine-linux |  07-31-2026 |               7/9 |         No |        jdk8u502-b07_adopt|
|    ppc64le|        linux |  07-31-2026 |               7/9 |         No |        jdk8u502-b07_adopt|
|      ppc64|          aix |  07-31-2026 |               7/9 |         No |        jdk8u502-b07_adopt|
|    aarch64|        linux |  07-31-2026 |               2/9 |         No |        jdk8u502-b07_adopt|
|        x64|      windows |  07-31-2026 |               2/9 |         No |        jdk8u502-b07_adopt|
|        x64|          mac |  07-31-2026 |               2/9 |         No |        jdk8u502-b07_adopt|

On-Time 0(0%)  Late: 7(100%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-11.0.32-ga| Wed Jul  8 16:16:00 UTC 2026 | Tue Jul 21 20:25:59 UTC 2026 |               -13 |
|       jdk-11.0.32+9_adopt| Tue Jul 21 21:07:16 UTC 2026 | Tue Jul 21 21:07:16 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  07-24-2026 |               2/2 |        Yes |       jdk-11.0.32+9_adopt|
|    aarch64|        linux |  07-24-2026 |               2/2 |        Yes |       jdk-11.0.32+9_adopt|
|        x64| alpine-linux |  07-27-2026 |               7/5 |        Yes |       jdk-11.0.32+9_adopt|
|    ppc64le|        linux |  07-27-2026 |               7/5 |        Yes |       jdk-11.0.32+9_adopt|
|      ppc64|          aix |  07-28-2026 |               7/6 |        Yes |       jdk-11.0.32+9_adopt|
|      s390x|        linux |  07-28-2026 |               7/6 |        Yes |       jdk-11.0.32+9_adopt|
|        arm|        linux |  07-29-2026 |               7/7 |        Yes |       jdk-11.0.32+9_adopt|
|        x64|      windows |  07-29-2026 |               2/7 |         No |       jdk-11.0.32+9_adopt|
|        x64|          mac |  07-30-2026 |               2/8 |         No |       jdk-11.0.32+9_adopt|
|    aarch64|          mac |  07-30-2026 |               2/8 |         No |       jdk-11.0.32+9_adopt|

On-Time 7(70%)  Late: 3(30%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-17.0.20-ga| Mon Jul 13 06:55:50 UTC 2026 | Tue Jul 21 21:09:12 UTC 2026 |                -8 |
|       jdk-17.0.20+8_adopt| Tue Jul 21 21:42:15 UTC 2026 | Tue Jul 21 21:42:15 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  07-24-2026 |               2/2 |        Yes |       jdk-17.0.20+8_adopt|
|    ppc64le|        linux |  07-24-2026 |               7/2 |        Yes |       jdk-17.0.20+8_adopt|
|        x64|          mac |  07-24-2026 |               2/2 |        Yes |       jdk-17.0.20+8_adopt|
|        x64| alpine-linux |  07-24-2026 |               7/2 |        Yes |       jdk-17.0.20+8_adopt|
|      s390x|        linux |  07-24-2026 |               7/2 |        Yes |       jdk-17.0.20+8_adopt|
|    riscv64|        linux |  07-27-2026 |               7/5 |        Yes |       jdk-17.0.20+8_adopt|
|        arm|        linux |  07-28-2026 |               7/6 |        Yes |       jdk-17.0.20+8_adopt|
|    aarch64|        linux |  07-28-2026 |               2/6 |         No |       jdk-17.0.20+8_adopt|
|        x64|      windows |  07-29-2026 |               2/7 |         No |       jdk-17.0.20+8_adopt|
|    aarch64|          mac |  07-30-2026 |               2/8 |         No |       jdk-17.0.20+8_adopt|
|      ppc64|          aix |  07-31-2026 |               7/9 |         No |       jdk-17.0.20+8_adopt|

On-Time 7(63%)  Late: 4(36%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-21.0.12-ga| Mon Jul 13 06:55:55 UTC 2026 | Tue Jul 21 21:03:40 UTC 2026 |                -8 |
|       jdk-21.0.12+8_adopt| Tue Jul 21 21:09:15 UTC 2026 | Tue Jul 21 21:09:16 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  07-24-2026 |               2/2 |        Yes |       jdk-21.0.12+8_adopt|
|    aarch64|        linux |  07-24-2026 |               2/2 |        Yes |       jdk-21.0.12+8_adopt|
|    ppc64le|        linux |  07-28-2026 |               7/6 |        Yes |       jdk-21.0.12+8_adopt|
|      ppc64|          aix |  07-28-2026 |               7/6 |        Yes |       jdk-21.0.12+8_adopt|
|        x64| alpine-linux |  07-28-2026 |               7/6 |        Yes |       jdk-21.0.12+8_adopt|
|    riscv64|        linux |  07-28-2026 |               7/6 |        Yes |       jdk-21.0.12+8_adopt|
|        x64|          mac |  07-28-2026 |               2/6 |         No |       jdk-21.0.12+8_adopt|
|      s390x|        linux |  07-28-2026 |               7/6 |        Yes |       jdk-21.0.12+8_adopt|
|        x64|      windows |  07-29-2026 |               2/7 |         No |       jdk-21.0.12+8_adopt|
|    aarch64|          mac |  07-30-2026 |               2/8 |         No |       jdk-21.0.12+8_adopt|
|    aarch64|      windows |  07-31-2026 |               7/9 |         No |       jdk-21.0.12+8_adopt|
|    aarch64| alpine-linux |  07-31-2026 |               7/9 |         No |       jdk-21.0.12+8_adopt|

On-Time 7(58%)  Late: 5(41%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-25.0.4-ga| Mon Jul 13 06:56:01 UTC 2026 | Tue Jul 21 20:45:19 UTC 2026 |                -8 |
|        jdk-25.0.4+7_adopt| Tue Jul 21 21:45:16 UTC 2026 | Tue Jul 21 21:45:17 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|      windows |  07-27-2026 |               2/5 |         No |        jdk-25.0.4+7_adopt|
|        x64|          mac |  07-28-2026 |               2/6 |         No |        jdk-25.0.4+7_adopt|
|    aarch64|          mac |  07-28-2026 |               2/6 |         No |        jdk-25.0.4+7_adopt|
|      ppc64|          aix |  07-29-2026 |               7/7 |        Yes |        jdk-25.0.4+7_adopt|
|    aarch64|        linux |  07-29-2026 |               2/7 |         No |        jdk-25.0.4+7_adopt|
|    ppc64le|        linux |  07-29-2026 |               7/7 |        Yes |        jdk-25.0.4+7_adopt|
|        x64| alpine-linux |  07-29-2026 |               7/7 |        Yes |        jdk-25.0.4+7_adopt|
|    riscv64|        linux |  07-29-2026 |               7/7 |        Yes |        jdk-25.0.4+7_adopt|
|        x64|        linux |  07-29-2026 |               2/7 |         No |        jdk-25.0.4+7_adopt|
|      s390x|        linux |  07-30-2026 |               7/8 |         No |        jdk-25.0.4+7_adopt|
|    aarch64| alpine-linux |  07-31-2026 |               7/9 |         No |        jdk-25.0.4+7_adopt|

On-Time 4(36%)  Late: 7(63%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-26.0.2-ga| Wed Jun 17 07:37:29 UTC 2026 | Tue Jul 21 15:41:58 UTC 2026 |               -34 |
|       jdk-26.0.2+10_adopt| Tue Jul 21 16:30:14 UTC 2026 | Tue Jul 21 16:30:15 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|          mac |  07-28-2026 |               2/6 |         No |       jdk-26.0.2+10_adopt|
|    aarch64|          mac |  07-28-2026 |               2/6 |         No |       jdk-26.0.2+10_adopt|
|        x64|        linux |  07-29-2026 |               2/7 |         No |       jdk-26.0.2+10_adopt|
|    aarch64|        linux |  07-29-2026 |               2/7 |         No |       jdk-26.0.2+10_adopt|
|      ppc64|          aix |  07-31-2026 |               7/9 |         No |       jdk-26.0.2+10_adopt|
|    riscv64|        linux |  07-31-2026 |               7/9 |         No |       jdk-26.0.2+10_adopt|
|        x64| alpine-linux |  07-31-2026 |               7/9 |         No |       jdk-26.0.2+10_adopt|
|    aarch64| alpine-linux |  07-31-2026 |               7/9 |         No |       jdk-26.0.2+10_adopt|
|    ppc64le|        linux |  07-31-2026 |               7/9 |         No |       jdk-26.0.2+10_adopt|
|        x64|      windows |  08-03-2026 |              2/12 |         No |       jdk-26.0.2+10_adopt|
|      s390x|        linux |  08-03-2026 |              7/12 |         No |       jdk-26.0.2+10_adopt|

On-Time 0(0%)  Late: 11(100%)

</details>

<details><summary>April 2026</summary>

This is the first release with 5 LTS versions plus latest version.  This means more products than we have ever previously produced, and it is pushing our infrastructure to breaking points.  During this release, Jenkins crashed several times, pipelines had to be restarted from the beginning.  The team managed to recover but it caused overall delays and frustration.  Capacity planning and fundraising are underway in order to be able to be more able to deliver within our targeted goals.

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u492-ga| Fri Apr 17 17:04:32 UTC 2026 | Wed Apr 22 12:39:07 UTC 2026 |                -4 |
|        jdk8u492-b09_adopt| Wed Apr 22 13:14:14 UTC 2026 | Wed Apr 22 13:14:14 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  05-04-2026 |              2/11 |         No |        jdk8u492-b09_adopt|
|    aarch64|        linux |  05-04-2026 |              2/11 |         No |        jdk8u492-b09_adopt|
|        x64|          mac |  05-04-2026 |              2/12 |         No |        jdk8u492-b09_adopt|
|        arm|        linux |  05-05-2026 |              7/12 |         No | jdk8u492-b09-aarch32-20260428_adopt|
|        x64| alpine-linux |  05-05-2026 |              7/13 |         No |        jdk8u492-b09_adopt|
|      ppc64|          aix |  05-06-2026 |              7/13 |         No |        jdk8u492-b09_adopt|
|    ppc64le|        linux |  05-06-2026 |              7/13 |         No |        jdk8u492-b09_adopt|
|        x64|      windows |  05-12-2026 |              2/19 |         No |        jdk8u492-b09_adopt|

On-Time 0(0%)  Late: 8(100%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-11.0.31-ga| Thu Apr 16 21:03:39 UTC 2026 | Wed Apr 22 13:38:13 UTC 2026 |                -5 |
|      jdk-11.0.31+11_adopt| Wed Apr 22 13:07:14 UTC 2026 | Wed Apr 22 13:07:14 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  04-28-2026 |               2/5 |         No |      jdk-11.0.31+11_adopt|
|      ppc64|          aix |  04-28-2026 |               7/5 |        Yes |      jdk-11.0.31+11_adopt|
|    aarch64|          mac |  04-28-2026 |               2/5 |         No |      jdk-11.0.31+11_adopt|
|        x64|          mac |  04-28-2026 |               2/5 |         No |      jdk-11.0.31+11_adopt|
|    ppc64le|        linux |  04-28-2026 |               7/6 |        Yes |      jdk-11.0.31+11_adopt|
|        x64|      windows |  04-28-2026 |               2/6 |         No |      jdk-11.0.31+11_adopt|
|      s390x|        linux |  04-28-2026 |               7/6 |        Yes |      jdk-11.0.31+11_adopt|
|    aarch64|        linux |  04-29-2026 |               2/6 |         No |      jdk-11.0.31+11_adopt|
|        arm|        linux |  04-29-2026 |               7/6 |        Yes |      jdk-11.0.31+11_adopt|
|        x64| alpine-linux |  04-29-2026 |               7/6 |        Yes |      jdk-11.0.31+11_adopt|

On-Time 5(50%)  Late: 5(50%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-17.0.19-ga| Fri Apr 17 19:11:39 UTC 2026 | Fri Apr 17 19:19:08 UTC 2026 |                 0 |
|      jdk-17.0.19+10_adopt| Tue Apr 21 20:42:14 UTC 2026 | Tue Apr 21 20:42:15 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  04-22-2026 |               2/0 |        Yes |      jdk-17.0.19+10_adopt|
|    ppc64le|        linux |  04-23-2026 |               7/1 |        Yes |      jdk-17.0.19+10_adopt|
|        x64| alpine-linux |  04-24-2026 |               7/2 |        Yes |      jdk-17.0.19+10_adopt|
|        x64|          mac |  04-28-2026 |               2/6 |         No |      jdk-17.0.19+10_adopt|
|    aarch64|          mac |  04-28-2026 |               2/6 |         No |      jdk-17.0.19+10_adopt|
|      ppc64|          aix |  04-29-2026 |               7/7 |        Yes |      jdk-17.0.19+10_adopt|
|    riscv64|        linux |  04-29-2026 |               7/7 |        Yes |      jdk-17.0.19+10_adopt|
|    aarch64|        linux |  04-30-2026 |               2/8 |         No |      jdk-17.0.19+10_adopt|
|        x64|      windows |  05-04-2026 |              2/12 |         No |      jdk-17.0.19+10_adopt|
|        arm|        linux |  05-04-2026 |              7/12 |         No |      jdk-17.0.19+10_adopt|
|      s390x|        linux |  05-04-2026 |              7/12 |         No |      jdk-17.0.19+10_adopt|

On-Time 5(45%)  Late: 6(54%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-21.0.11-ga| Fri Apr 17 19:09:35 UTC 2026 | Fri Apr 17 19:16:52 UTC 2026 |                 0 |
|      jdk-21.0.11+10_adopt| Tue Apr 21 21:09:15 UTC 2026 | Tue Apr 21 21:09:15 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64| alpine-linux |  04-23-2026 |               7/1 |        Yes |      jdk-21.0.11+10_adopt|
|        x64|        linux |  04-23-2026 |               2/1 |        Yes |      jdk-21.0.11+10_adopt|
|        x64| alpine-linux |  04-25-2026 |               7/3 |        Yes |      jdk-21.0.11+10_adopt|
|    aarch64|          mac |  04-27-2026 |               2/5 |         No |      jdk-21.0.11+10_adopt|
|        x64|          mac |  04-27-2026 |               2/5 |         No |      jdk-21.0.11+10_adopt|
|      ppc64|          aix |  04-28-2026 |               7/6 |        Yes |      jdk-21.0.11+10_adopt|
|        x64|      windows |  04-28-2026 |               2/6 |         No |      jdk-21.0.11+10_adopt|
|    aarch64|        linux |  04-30-2026 |               2/8 |         No |      jdk-21.0.11+10_adopt|
|    ppc64le|        linux |  04-30-2026 |               7/8 |         No |      jdk-21.0.11+10_adopt|
|      s390x|        linux |  05-04-2026 |              7/12 |         No |      jdk-21.0.11+10_adopt|
|    riscv64|        linux |  05-04-2026 |              7/12 |         No |      jdk-21.0.11+10_adopt|
|    aarch64|      windows |  05-14-2026 |              7/22 |         No |      jdk-21.0.11+10_adopt|

On-Time 4(33%)  Late: 8(66%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-25.0.3-ga| Fri Apr 17 19:08:13 UTC 2026 | Fri Apr 17 19:15:48 UTC 2026 |                 0 |
|        jdk-25.0.3+9_adopt| Tue Apr 21 20:45:16 UTC 2026 | Tue Apr 21 20:45:16 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  04-22-2026 |               2/0 |        Yes |        jdk-25.0.3+9_adopt|
|      s390x|        linux |  04-22-2026 |               7/0 |        Yes |        jdk-25.0.3+9_adopt|
|    aarch64| alpine-linux |  04-23-2026 |               7/1 |        Yes |        jdk-25.0.3+9_adopt|
|    ppc64le|        linux |  04-24-2026 |               7/2 |        Yes |        jdk-25.0.3+9_adopt|
|        x64| alpine-linux |  04-24-2026 |               7/2 |        Yes |        jdk-25.0.3+9_adopt|
|    aarch64|          mac |  04-24-2026 |               2/2 |        Yes |        jdk-25.0.3+9_adopt|
|        x64|          mac |  04-24-2026 |               2/2 |        Yes |        jdk-25.0.3+9_adopt|
|    riscv64|        linux |  04-28-2026 |               7/7 |        Yes |        jdk-25.0.3+9_adopt|
|        x64|      windows |  04-29-2026 |               2/7 |         No |        jdk-25.0.3+9_adopt|
|      ppc64|          aix |  04-29-2026 |               7/7 |        Yes |        jdk-25.0.3+9_adopt|
|    aarch64|        linux |  04-30-2026 |               2/8 |         No |        jdk-25.0.3+9_adopt|

On-Time 9(81%)  Late: 2(18%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-26.0.1-ga| Tue Mar 10 15:42:26 UTC 2026 | Tue Apr 21 15:41:39 UTC 2026 |               -41 |
|        jdk-26.0.1+8_adopt| Tue Apr 21 16:30:15 UTC 2026 | Tue Apr 21 16:30:16 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  05-06-2026 |              2/14 |         No |        jdk-26.0.1+8_adopt|
|    aarch64|        linux |  05-06-2026 |              2/14 |         No |        jdk-26.0.1+8_adopt|
|    aarch64| alpine-linux |  05-06-2026 |              7/14 |         No |        jdk-26.0.1+8_adopt|
|      ppc64|          aix |  05-06-2026 |              7/15 |         No |        jdk-26.0.1+8_adopt|
|    ppc64le|        linux |  05-07-2026 |              7/15 |         No |        jdk-26.0.1+8_adopt|
|    riscv64|        linux |  05-07-2026 |              7/15 |         No |        jdk-26.0.1+8_adopt|
|      s390x|        linux |  05-07-2026 |              7/15 |         No |        jdk-26.0.1+8_adopt|
|        x64| alpine-linux |  05-07-2026 |              7/15 |         No |        jdk-26.0.1+8_adopt|
|    aarch64|          mac |  05-07-2026 |              2/15 |         No |        jdk-26.0.1+8_adopt|
|        x64|          mac |  05-07-2026 |              2/15 |         No |        jdk-26.0.1+8_adopt|
|        x64|      windows |  05-15-2026 |              2/23 |         No |        jdk-26.0.1+8_adopt|

On-Time 0(0%)  Late: 11(100%)

---



</details>

<details><summary>March 2026</summary>

March 2026 has not been calculated, will have to account for the loss of time due to delays in questioning TCK material described in this [issue comment](https://github.com/adoptium/temurin/issues/115#issuecomment-4155570735).
</details>

<details><summary>January 2026</summary>

JDK25 aarch64 Windows will not be published.  x32 Windows, sparcv9 Solaris, and x86-64 Solaris were not part of this release, as they have been removed from the program plan.  Improvements have been made in release times on Linux platforms, so we will now turn attention to improving Windows and Mac delivery times for April 2026 release as they are still not good.   

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u482-ga| Wed Jan 14 04:15:56 UTC 2026 | Wed Jan 21 04:37:36 UTC 2026 |                -7 |
|        jdk8u482-b08_adopt| Wed Jan 21 05:14:12 UTC 2026 | Wed Jan 21 05:14:12 UTC 2026 |                 0 |

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    ppc64le|        linux |  01-29-2026 |               7/8 |         No |        jdk8u482-b08_adopt|
|        x64|        linux |  02-02-2026 |              2/12 |         No |        jdk8u482-b08_adopt|
|    aarch64|        linux |  02-02-2026 |              2/12 |         No |        jdk8u482-b08_adopt|
|        x64| alpine-linux |  02-02-2026 |              7/12 |         No |        jdk8u482-b08_adopt|
|      ppc64|          aix |  02-03-2026 |              7/13 |         No |        jdk8u482-b08_adopt|
|        arm|        linux |  02-04-2026 |              7/14 |         No | jdk8u482-b08-aarch32-20260122_adopt|
|        x64|          mac |  02-04-2026 |              2/14 |         No |        jdk8u482-b08_adopt|
|        x64|      windows |  02-04-2026 |              2/14 |         No |        jdk8u482-b08_adopt|

On-Time 0(0%)  Late: 8(100%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-11.0.30-ga| Wed Jan 14 04:13:54 UTC 2026 | Wed Jan 21 04:41:06 UTC 2026 |                -7 |
|       jdk-11.0.30+7_adopt| Wed Jan 21 05:07:12 UTC 2026 | Wed Jan 21 05:07:12 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  01-28-2026 |               2/7 |         No |       jdk-11.0.30+7_adopt|
|    ppc64le|        linux |  01-28-2026 |               7/7 |        Yes |       jdk-11.0.30+7_adopt|
|        x64| alpine-linux |  01-28-2026 |               7/7 |        Yes |       jdk-11.0.30+7_adopt|
|        arm|        linux |  02-03-2026 |              7/13 |         No |       jdk-11.0.30+7_adopt|
|      s390x|        linux |  02-03-2026 |              7/13 |         No |       jdk-11.0.30+7_adopt|
|        x64|      windows |  02-03-2026 |              2/13 |         No |       jdk-11.0.30+7_adopt|
|    aarch64|        linux |  02-03-2026 |              2/13 |         No |       jdk-11.0.30+7_adopt|
|      ppc64|          aix |  02-03-2026 |              7/13 |         No |       jdk-11.0.30+7_adopt|
|        x64|          mac |  02-03-2026 |              2/13 |         No |       jdk-11.0.30+7_adopt|
|    aarch64|          mac |  02-04-2026 |              2/14 |         No |       jdk-11.0.30+7_adopt|

On-Time 2(20%)  Late: 8(80%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-17.0.18-ga| Thu Jan 15 15:23:06 UTC 2026 | Thu Jan 15 15:47:17 UTC 2026 |                 0 |
|       jdk-17.0.18+8_adopt| Tue Jan 20 21:42:13 UTC 2026 | Tue Jan 20 21:42:13 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  01-21-2026 |               2/0 |        Yes |       jdk-17.0.18+8_adopt|
|        x64| alpine-linux |  01-21-2026 |               7/0 |        Yes |       jdk-17.0.18+8_adopt|
|    riscv64|        linux |  01-22-2026 |               7/1 |        Yes |       jdk-17.0.18+8_adopt|
|    ppc64le|        linux |  01-23-2026 |               7/2 |        Yes |       jdk-17.0.18+8_adopt|
|      s390x|        linux |  01-23-2026 |               7/2 |        Yes |       jdk-17.0.18+8_adopt|
|        arm|        linux |  01-23-2026 |               7/2 |        Yes |       jdk-17.0.18+8_adopt|
|    aarch64|        linux |  01-29-2026 |               2/8 |         No |       jdk-17.0.18+8_adopt|
|      ppc64|          aix |  02-02-2026 |              7/12 |         No |       jdk-17.0.18+8_adopt|
|        x64|          mac |  02-03-2026 |              2/13 |         No |       jdk-17.0.18+8_adopt|
|    aarch64|          mac |  02-04-2026 |              2/14 |         No |       jdk-17.0.18+8_adopt|
|        x64|      windows |  02-04-2026 |              2/14 |         No |       jdk-17.0.18+8_adopt|

On-Time 6(54%)  Late: 5(45%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-21.0.10-ga| Thu Jan 15 15:34:19 UTC 2026 | Thu Jan 15 15:48:27 UTC 2026 |                 0 |
|       jdk-21.0.10+7_adopt| Tue Jan 20 22:01:33 UTC 2026 | Tue Jan 20 22:01:34 UTC 2026 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  01-21-2026 |               2/0 |        Yes |       jdk-21.0.10+7_adopt|
|        x64| alpine-linux |  01-21-2026 |               7/0 |        Yes |       jdk-21.0.10+7_adopt|
|    aarch64| alpine-linux |  01-22-2026 |               7/1 |        Yes |       jdk-21.0.10+7_adopt|
|    ppc64le|        linux |  01-23-2026 |               7/2 |        Yes |       jdk-21.0.10+7_adopt|
|    riscv64|        linux |  01-27-2026 |               7/6 |        Yes |       jdk-21.0.10+7_adopt|
|    aarch64|        linux |  01-28-2026 |               2/7 |         No |       jdk-21.0.10+7_adopt|
|      ppc64|          aix |  01-29-2026 |               7/8 |         No |       jdk-21.0.10+7_adopt|
|      s390x|        linux |  01-29-2026 |               7/8 |         No |       jdk-21.0.10+7_adopt|
|        x64|          mac |  01-30-2026 |               2/9 |         No |       jdk-21.0.10+7_adopt|
|    aarch64|          mac |  02-03-2026 |              2/13 |         No |       jdk-21.0.10+7_adopt|
|        x64|      windows |  02-03-2026 |              2/13 |         No |       jdk-21.0.10+7_adopt|
|    aarch64|      windows |  02-05-2026 |              7/15 |         No |       jdk-21.0.10+7_adopt|

On-Time 5(41%)  Late: 7(58%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-25.0.2-ga| Thu Dec 18 08:04:02 UTC 2025 | Tue Jan 20 20:15:18 UTC 2026 |               -33 |
|       jdk-25.0.2+10_adopt| Wed Jan 21 09:20:26 UTC 2026 | Wed Jan 21 09:22:22 UTC 2026 |                 0 |

---

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64| alpine-linux |  01-22-2026 |               7/0 |        Yes |       jdk-25.0.2+10_adopt|
|        x64|        linux |  01-22-2026 |               2/1 |        Yes |       jdk-25.0.2+10_adopt|
|    riscv64|        linux |  01-23-2026 |               7/1 |        Yes |       jdk-25.0.2+10_adopt|
|    ppc64le|        linux |  01-23-2026 |               7/2 |        Yes |       jdk-25.0.2+10_adopt|
|      s390x|        linux |  01-23-2026 |               7/2 |        Yes |       jdk-25.0.2+10_adopt|
|        x64| alpine-linux |  01-26-2026 |               7/5 |        Yes |       jdk-25.0.2+10_adopt|
|    aarch64|        linux |  01-29-2026 |               2/8 |         No |       jdk-25.0.2+10_adopt|
|      ppc64|          aix |  01-29-2026 |               7/8 |         No |       jdk-25.0.2+10_adopt|
|    aarch64|          mac |  01-30-2026 |               2/8 |         No |       jdk-25.0.2+10_adopt|
|        x64|      windows |  01-30-2026 |               2/9 |         No |       jdk-25.0.2+10_adopt|
|        x64|          mac |  02-02-2026 |              2/12 |         No |       jdk-25.0.2+10_adopt|

On-Time 6(54%)  Late: 5(45%)


</details>

<details><summary>October 2025</summary>

JDK25 aarch64 Windows will not be published (not passing all required test targets).  Larger than normal set of infrastructure issues in the Temurin Compliance project, listed in the TC retrospective, needs coordinated plan to ensure does not repeat in future release periods.  JDK17 win32 was delayed due to compiler changes that broke testing, we had to fall back to previous compiler environment from July in order to publish this platform.  The golf score was particularly high, in part to the JDK17 win32 (22 days late) and the 2 JDK8 Solaris platforms (cumulatively 54 days late).  Those 3 products accounted for 76 of the 277 days over. 

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u472-ga| Mon Oct 13 21:25:43 UTC 2025 | Wed Oct 22 01:18:09 UTC 2025 |                -8 |
|        jdk8u472-b08_adopt| Wed Oct 22 02:14:58 UTC 2025 | Wed Oct 22 02:14:58 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64| alpine-linux |  10-24-2025 |               7/2 |        Yes |        jdk8u472-b08_adopt|
|        x64|        linux |  10-28-2025 |               2/6 |         No |        jdk8u472-b08_adopt|
|    aarch64|        linux |  10-29-2025 |               2/7 |         No |        jdk8u472-b08_adopt|
|        x64|      windows |  10-30-2025 |               2/7 |         No |        jdk8u472-b08_adopt|
|    ppc64le|        linux |  11-04-2025 |              7/13 |         No |        jdk8u472-b08_adopt|
|        x64|          mac |  11-06-2025 |              2/15 |         No |        jdk8u472-b08_adopt|
|      ppc64|          aix |  11-06-2025 |              7/15 |         No |        jdk8u472-b08_adopt|
|        arm|        linux |  11-07-2025 |              7/16 |         No | jdk8u472-b08-aarch32-20251022_adopt|
|        x32|      windows |  11-08-2025 |              7/17 |         No |        jdk8u472-b08_adopt|
|        x64|      solaris |  11-25-2025 |              7/34 |         No |        jdk8u472-b08_adopt|
|    sparcv9|      solaris |  11-25-2025 |              7/34 |         No |        jdk8u472-b08_adopt|

On-Time 1(9%)  Late: 10(90%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-11.0.29-ga| Mon Oct 13 21:11:58 UTC 2025 | Wed Oct 22 01:14:29 UTC 2025 |                -8 |
|       jdk-11.0.29+7_adopt| Wed Oct 22 02:08:07 UTC 2025 | Wed Oct 22 02:08:07 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64| alpine-linux |  10-27-2025 |               7/5 |        Yes |       jdk-11.0.29+7_adopt|
|        x64|        linux |  10-28-2025 |               2/6 |         No |       jdk-11.0.29+7_adopt|
|    aarch64|        linux |  10-30-2025 |               2/8 |         No |       jdk-11.0.29+7_adopt|
|    aarch64|          mac |  10-30-2025 |               2/8 |         No |       jdk-11.0.29+7_adopt|
|        x64|      windows |  11-01-2025 |              2/10 |         No |       jdk-11.0.29+7_adopt|
|      ppc64|          aix |  11-03-2025 |              7/12 |         No |       jdk-11.0.29+7_adopt|
|      s390x|        linux |  11-04-2025 |              7/13 |         No |       jdk-11.0.29+7_adopt|
|    ppc64le|        linux |  11-05-2025 |              7/14 |         No |       jdk-11.0.29+7_adopt|
|        x64|          mac |  11-06-2025 |              2/15 |         No |       jdk-11.0.29+7_adopt|
|        x32|      windows |  11-07-2025 |              7/16 |         No |       jdk-11.0.29+7_adopt|
|        arm|        linux |  11-07-2025 |              7/16 |         No |       jdk-11.0.29+7_adopt|

On-Time 1(9%)  Late: 10(90%)


---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-17.0.17-ga| Mon Oct 13 07:48:04 UTC 2025 | Mon Oct 13 07:53:09 UTC 2025 |                 0 |
|      jdk-17.0.17+10_adopt| Tue Oct 21 21:43:15 UTC 2025 | Tue Oct 21 21:43:15 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  10-23-2025 |               2/1 |        Yes |      jdk-17.0.17+10_adopt|
|    aarch64|          mac |  10-23-2025 |               2/1 |        Yes |      jdk-17.0.17+10_adopt|
|        x64| alpine-linux |  10-24-2025 |               7/2 |        Yes |      jdk-17.0.17+10_adopt|
|    aarch64|        linux |  10-26-2025 |               2/4 |         No |      jdk-17.0.17+10_adopt|
|        arm|        linux |  10-26-2025 |               7/4 |        Yes |      jdk-17.0.17+10_adopt|
|        x64|      windows |  10-30-2025 |               2/8 |         No |      jdk-17.0.17+10_adopt|
|      ppc64|          aix |  11-03-2025 |              7/12 |         No |      jdk-17.0.17+10_adopt|
|    riscv64|        linux |  11-03-2025 |              7/12 |         No |      jdk-17.0.17+10_adopt|
|    ppc64le|        linux |  11-05-2025 |              7/14 |         No |      jdk-17.0.17+10_adopt|
|        x64|          mac |  11-06-2025 |              2/15 |         No |      jdk-17.0.17+10_adopt|
|      s390x|        linux |  11-06-2025 |              7/15 |         No |      jdk-17.0.17+10_adopt|
|        x32|      windows |  11-20-2025 |              7/29 |         No |      jdk-17.0.17+10_adopt|

On-Time 4(33%)  Late: 8(66%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-21.0.9-ga| Mon Oct 13 07:49:24 UTC 2025 | Mon Oct 13 07:51:47 UTC 2025 |                 0 |
|       jdk-21.0.9+10_adopt| Tue Oct 21 22:10:21 UTC 2025 | Tue Oct 21 22:10:21 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|          mac |  10-23-2025 |               2/1 |        Yes |       jdk-21.0.9+10_adopt|
|        x64|        linux |  10-23-2025 |               2/1 |        Yes |       jdk-21.0.9+10_adopt|
|      s390x|        linux |  10-24-2025 |               7/2 |        Yes |       jdk-21.0.9+10_adopt|
|        x64| alpine-linux |  10-24-2025 |               7/2 |        Yes |       jdk-21.0.9+10_adopt|
|    aarch64| alpine-linux |  10-24-2025 |               7/2 |        Yes |       jdk-21.0.9+10_adopt|
|    aarch64|        linux |  10-30-2025 |               2/8 |         No |       jdk-21.0.9+10_adopt|
|        x64|      windows |  10-30-2025 |               2/9 |         No |       jdk-21.0.9+10_adopt|
|    riscv64|        linux |  10-31-2025 |               7/9 |         No |       jdk-21.0.9+10_adopt|
|      ppc64|          aix |  10-31-2025 |               7/9 |         No |       jdk-21.0.9+10_adopt|
|    ppc64le|        linux |  11-03-2025 |              7/12 |         No |       jdk-21.0.9+10_adopt|
|    aarch64|      windows |  11-03-2025 |              7/12 |         No |       jdk-21.0.9+10_adopt|
|        x64|          mac |  11-03-2025 |              2/12 |         No |       jdk-21.0.9+10_adopt|

On-Time 5(41%)  Late: 7(58%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-25.0.1-ga| Thu Sep 25 16:16:56 UTC 2025 | Wed Oct 22 09:50:02 UTC 2025 |               -26 |
|        jdk-25.0.1+8_adopt| Wed Oct 22 10:03:38 UTC 2025 | Wed Oct 22 10:03:38 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64| alpine-linux |  10-24-2025 |               7/1 |        Yes |        jdk-25.0.1+8_adopt|
|      s390x|        linux |  10-24-2025 |               7/2 |        Yes |        jdk-25.0.1+8_adopt|
|        x64|        linux |  10-24-2025 |               2/2 |        Yes |        jdk-25.0.1+8_adopt|
|    aarch64| alpine-linux |  10-26-2025 |               7/4 |        Yes |        jdk-25.0.1+8_adopt|
|    aarch64|        linux |  10-28-2025 |               2/6 |         No |        jdk-25.0.1+8_adopt|
|    riscv64|        linux |  10-28-2025 |               7/6 |        Yes |        jdk-25.0.1+8_adopt|
|        x64|          mac |  10-29-2025 |               2/6 |         No |        jdk-25.0.1+8_adopt|
|        x64|      windows |  10-29-2025 |               2/6 |         No |        jdk-25.0.1+8_adopt|
|    aarch64|          mac |  10-29-2025 |               2/6 |         No |        jdk-25.0.1+8_adopt|
|    ppc64le|        linux |  10-30-2025 |               7/8 |         No |        jdk-25.0.1+8_adopt|
|      ppc64|          aix |  10-31-2025 |               7/9 |         No |        jdk-25.0.1+8_adopt|

On-Time 5(45%)  Late: 6(54%)

</details>

<details><summary>September 2025</summary>

x64 and aarch64 Windows required a respin relating to [OOM failure in GC testcases](https://github.com/adoptium/aqa-tests/issues/6592).

As with all March and Sept feature releases, unlike corporate distributions, Adoptium / Eclipse Foundation has not been provided Early Access (EA) to the TCK material for new JDK versions.  This means that the Temurin Compliance project gets General Availability (GA) TCK material around the same time or after the OpenJDK GA tag drops.  Once GA TCK material is available, we start our 'countdown' for delivery targets.  Temurin Compliance committers have never seen or run the TCK material against Temurin ahead of this date.  Delivery targets become challenging if there is new test material that needs additional machine configuration or updates to automation scripts.  aarch64 Windows is not published, further triage / fixes required.

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|                 jdk-25-ga| Tue Aug 12 17:15:36 UTC 2025 | Tue Sep 16 13:03:22 UTC 2025 |               -34 |
|           jdk-25+36_adopt| Thu Aug 14 17:14:47 UTC 2025 | Thu Aug 14 17:14:50 UTC 2025 |                 0 |
|           GA TCK material availability|  | Tue Sep 16 2025 |                  |

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64| alpine-linux |  09-19-2025 |              7/3 |         Yes |           jdk-25+36_adopt|
|        x64|        linux |  09-22-2025 |              2/6 |         No |           jdk-25+36_adopt|
|    ppc64le|        linux |  09-22-2025 |              7/6 |         Yes|           jdk-25+36_adopt|
|    aarch64| alpine-linux |  09-22-2025 |              7/6 |         Yes|           jdk-25+36_adopt|
|      s390x|        linux |  09-22-2025 |              7/6 |         Yes|           jdk-25+36_adopt|
|    riscv64|        linux |  09-22-2025 |              7/6 |         Yes|           jdk-25+36_adopt|
|        x64|      windows |  09-23-2025 |              2/7 |         No |           jdk-25+36_adopt|
|        x64|          mac |  09-23-2025 |              2/7 |         No |           jdk-25+36_adopt|
|    aarch64|          mac |  09-24-2025 |              2/8 |         No |           jdk-25+36_adopt|
|    aarch64|        linux |  09-25-2025 |              2/9 |         No |           jdk-25+36_adopt|
|      ppc64|          aix |  09-27-2025 |              7/11|         No |           jdk-25+36_adopt|

On-Time 5(45%)  Late: 6(54%)


</details>

<details><summary>July 2025</summary>

Temurin compliance has reduction in people staffing it (1 FTE, in the first week, 2 FTE in subsequent weeks, down from as many as 10 FTE from past releases), increased amount of automation that is being fully exercised for the first time during this release.  Public build and test also experienced problems, 'no space left on device', queue times for machines over a day long for some platforms.  Many machine issues impacting TC work (several Windows machines offline, s390x nodes offline, AIX 7.2 node not enough swap space).  Solaris and AIX were especially late (which is in keeping with the fact that those platforms are not covered by Arctic automation).


|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u462-ga| Tue Jul  8 00:47:50 UTC 2025 | Tue Jul 15 23:46:06 UTC 2025 |                -7 |
|        jdk8u462-b08_adopt| Wed Jul 16 00:14:33 UTC 2025 | Wed Jul 16 00:14:33 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64| alpine-linux |  07-21-2025 |               7/5 |        Yes |        jdk8u462-b08_adopt|
|    aarch64|        linux |  07-22-2025 |               2/6 |         No |        jdk8u462-b08_adopt|
|        x64|        linux |  07-23-2025 |               2/7 |         No |        jdk8u462-b08_adopt|
|    ppc64le|        linux |  07-25-2025 |               7/9 |         No |        jdk8u462-b08_adopt|
|        x32|      windows |  07-25-2025 |               7/9 |         No |        jdk8u462-b08_adopt|
|        x64|      windows |  07-26-2025 |              2/10 |         No |        jdk8u462-b08_adopt|
|        x64|          mac |  07-28-2025 |              2/12 |         No |        jdk8u462-b08_adopt|
|      ppc64|          aix |  07-29-2025 |              7/13 |         No |        jdk8u462-b08_adopt|
|        arm|        linux |  07-29-2025 |              7/13 |         No | jdk8u462-b08-aarch32-20250718_adopt|
|    sparcv9|      solaris |  08-07-2025 |              7/22 |         No |        jdk8u462-b08_adopt|
|        x64|      solaris |  08-08-2025 |              7/23 |         No |        jdk8u462-b08_adopt|

On-Time 1(9%)  Late: 10(90%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-11.0.28-ga| Tue Jul  8 00:39:10 UTC 2025 | Wed Jul 16 00:29:21 UTC 2025 |                -7 |
|       jdk-11.0.28+6_adopt| Wed Jul 16 01:07:43 UTC 2025 | Wed Jul 16 01:07:43 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  07-18-2025 |               2/2 |        Yes |       jdk-11.0.28+6_adopt|
|        x64|          mac |  07-18-2025 |               2/2 |        Yes |       jdk-11.0.28+6_adopt|
|        x64| alpine-linux |  07-21-2025 |               7/5 |        Yes |       jdk-11.0.28+6_adopt|
|    aarch64|        linux |  07-21-2025 |               2/5 |         No |       jdk-11.0.28+6_adopt|
|    aarch64|          mac |  07-22-2025 |               2/6 |         No |       jdk-11.0.28+6_adopt|
|        arm|        linux |  07-23-2025 |               7/7 |        Yes |       jdk-11.0.28+6_adopt|
|        x64|      windows |  07-23-2025 |               2/7 |         No |       jdk-11.0.28+6_adopt|
|    ppc64le|        linux |  07-23-2025 |               7/7 |        Yes |       jdk-11.0.28+6_adopt|
|      s390x|        linux |  07-26-2025 |               7/9 |         No |       jdk-11.0.28+6_adopt|
|      ppc64|          aix |  07-26-2025 |               7/9 |         No |       jdk-11.0.28+6_adopt|
|        x32|      windows |  07-28-2025 |              7/12 |         No |       jdk-11.0.28+6_adopt|

On-Time 5(45%)  Late: 6(54%)

---


|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-17.0.16-ga| Wed Jul  9 05:52:02 UTC 2025 | Wed Jul  9 06:00:27 UTC 2025 |                 0 |
|       jdk-17.0.16+8_adopt| Tue Jul 15 20:42:39 UTC 2025 | Tue Jul 15 20:42:40 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|          mac |  07-17-2025 |               2/1 |        Yes |       jdk-17.0.16+8_adopt|
|        x64| alpine-linux |  07-18-2025 |               7/2 |        Yes |       jdk-17.0.16+8_adopt|
|    ppc64le|        linux |  07-18-2025 |               7/2 |        Yes |       jdk-17.0.16+8_adopt|
|        x64|        linux |  07-18-2025 |               2/2 |        Yes |       jdk-17.0.16+8_adopt|
|    aarch64|          mac |  07-21-2025 |               2/5 |         No |       jdk-17.0.16+8_adopt|
|    riscv64|        linux |  07-22-2025 |               7/6 |        Yes |       jdk-17.0.16+8_adopt|
|        x64|      windows |  07-22-2025 |               2/6 |         No |       jdk-17.0.16+8_adopt|
|        x32|      windows |  07-23-2025 |               7/7 |        Yes |       jdk-17.0.16+8_adopt|
|    aarch64|        linux |  07-24-2025 |               2/8 |         No |       jdk-17.0.16+8_adopt|
|      s390x|        linux |  07-25-2025 |              7/10 |         No |       jdk-17.0.16+8_adopt|
|      ppc64|          aix |  07-25-2025 |              7/10 |         No |       jdk-17.0.16+8_adopt|
|        arm|        linux |  07-28-2025 |              7/12 |         No |       jdk-17.0.16+8_adopt|

On-Time 6(50%)  Late: 6(50%)


---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-21.0.8-ga| Wed Jul  9 05:53:39 UTC 2025 | Wed Jul  9 05:58:20 UTC 2025 |                 0 |
|        jdk-21.0.8+9_adopt| Tue Jul 15 21:09:42 UTC 2025 | Tue Jul 15 21:09:42 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64| alpine-linux |  07-17-2025 |               7/1 |        Yes |        jdk-21.0.8+9_adopt|
|        x64|          mac |  07-17-2025 |               2/1 |        Yes |        jdk-21.0.8+9_adopt|
|    aarch64|        linux |  07-17-2025 |               2/1 |        Yes |        jdk-21.0.8+9_adopt|
|    ppc64le|        linux |  07-18-2025 |               7/2 |        Yes |        jdk-21.0.8+9_adopt|
|        x64| alpine-linux |  07-18-2025 |               7/2 |        Yes |        jdk-21.0.8+9_adopt|
|    aarch64|          mac |  07-18-2025 |               2/2 |        Yes |        jdk-21.0.8+9_adopt|
|        x64|        linux |  07-18-2025 |               2/2 |        Yes |        jdk-21.0.8+9_adopt|
|    riscv64|        linux |  07-18-2025 |               7/2 |        Yes |        jdk-21.0.8+9_adopt|
|      s390x|        linux |  07-22-2025 |               7/6 |        Yes |        jdk-21.0.8+9_adopt|
|        x64|      windows |  07-22-2025 |               2/6 |         No |        jdk-21.0.8+9_adopt|
|      ppc64|          aix |  07-22-2025 |               7/6 |        Yes |        jdk-21.0.8+9_adopt|
|    aarch64|      windows |  07-22-2025 |               7/6 |        Yes |        jdk-21.0.8+9_adopt|

On-Time 11(91%)  Late: 1(8%)


---


|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-24.0.2-ga| Fri Jun 27 08:03:14 UTC 2025 | Tue Jul 15 17:06:54 UTC 2025 |               -18 |
|       jdk-24.0.2+12_adopt| Tue Jul 15 17:26:47 UTC 2025 | Tue Jul 15 17:26:48 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|          mac |  07-17-2025 |               2/2 |        Yes |       jdk-24.0.2+12_adopt|
|        x64|        linux |  07-17-2025 |               2/2 |        Yes |       jdk-24.0.2+12_adopt|
|    ppc64le|        linux |  07-18-2025 |               7/2 |        Yes |       jdk-24.0.2+12_adopt|
|    aarch64| alpine-linux |  07-18-2025 |               7/2 |        Yes |       jdk-24.0.2+12_adopt|
|    riscv64|        linux |  07-18-2025 |               7/2 |        Yes |       jdk-24.0.2+12_adopt|
|        x64| alpine-linux |  07-18-2025 |               7/2 |        Yes |       jdk-24.0.2+12_adopt|
|        x64|          mac |  07-25-2025 |               2/9 |         No |       jdk-24.0.2+12_adopt|
|    aarch64|        linux |  07-25-2025 |               2/9 |         No |       jdk-24.0.2+12_adopt|
|        x64|      windows |  07-28-2025 |              2/13 |         No |       jdk-24.0.2+12_adopt|
|      s390x|        linux |  07-31-2025 |              7/16 |         No |       jdk-24.0.2+12_adopt|
|      ppc64|          aix |  08-13-2025 |              7/28 |         No |       jdk-24.0.2+12_adopt|

On-Time 6(54%)  Late: 5(45%)

</details>

<details><summary>April 2025</summary>

JDK24 aarch64 Windows not published (quality issues), JDK24 ppc64 AIX patched and published.  4 day Easter weekend occurred on the first weekend of this release which affected delivery times somewhat.

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u452-ga| Fri Apr 11 16:25:36 UTC 2025 | Tue Apr 15 23:29:54 UTC 2025 |                -4 |
|        jdk8u452-b09_adopt| Wed Apr 16 00:14:32 UTC 2025 | Wed Apr 16 00:14:33 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|        linux |  04-17-2025 |               2/1 |        Yes |        jdk8u452-b09_adopt|
|        x64|        linux |  04-17-2025 |               2/1 |        Yes |        jdk8u452-b09_adopt|
|        x64|      windows |  04-20-2025 |               2/4 |         No |        jdk8u452-b09_adopt|
|        x64|          mac |  04-20-2025 |               2/4 |         No |        jdk8u452-b09_adopt|
|      ppc64|          aix |  04-22-2025 |               7/6 |        Yes |        jdk8u452-b09_adopt|
|    ppc64le|        linux |  04-22-2025 |               7/6 |        Yes |        jdk8u452-b09_adopt|
|        x32|      windows |  04-23-2025 |               7/7 |        Yes |        jdk8u452-b09_adopt|
|        x64| alpine-linux |  04-24-2025 |               7/8 |         No |        jdk8u452-b09_adopt|
|        arm|        linux |  04-27-2025 |              7/11 |         No | jdk8u452-b09-aarch32-20250424_adopt|

On-Time 5(55%)  Late: 4(44%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-11.0.27-ga| Wed Apr  9 00:46:46 UTC 2025 | Wed Apr 16 00:20:15 UTC 2025 |                -6 |
|       jdk-11.0.27+6_adopt| Wed Apr 16 01:07:33 UTC 2025 | Wed Apr 16 01:07:33 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  04-17-2025 |               2/1 |        Yes |       jdk-11.0.27+6_adopt|
|    aarch64|        linux |  04-17-2025 |               2/1 |        Yes |       jdk-11.0.27+6_adopt|
|        x64|      windows |  04-17-2025 |               2/1 |        Yes |       jdk-11.0.27+6_adopt|
|        x64|          mac |  04-20-2025 |               2/4 |         No |       jdk-11.0.27+6_adopt|
|        x32|      windows |  04-22-2025 |               7/6 |        Yes |       jdk-11.0.27+6_adopt|
|    ppc64le|        linux |  04-22-2025 |               7/6 |        Yes |       jdk-11.0.27+6_adopt|
|    aarch64|          mac |  04-22-2025 |               2/6 |         No |       jdk-11.0.27+6_adopt|
|      ppc64|          aix |  04-23-2025 |               7/7 |        Yes |       jdk-11.0.27+6_adopt|
|        x64| alpine-linux |  04-23-2025 |               7/7 |        Yes |       jdk-11.0.27+6_adopt|
|        arm|        linux |  04-23-2025 |               7/7 |        Yes |       jdk-11.0.27+6_adopt|
|      s390x|        linux |  04-23-2025 |               7/7 |        Yes |       jdk-11.0.27+6_adopt|

On-Time 9(81%)  Late: 2(18%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-17.0.15-ga| Wed Apr  9 19:45:33 UTC 2025 | Wed Apr  9 20:38:23 UTC 2025 |                 0 |
|       jdk-17.0.15+6_adopt| Tue Apr 15 20:42:32 UTC 2025 | Tue Apr 15 20:42:32 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|          mac |  04-16-2025 |               2/0 |        Yes |       jdk-17.0.15+6_adopt|
|    aarch64|        linux |  04-16-2025 |               2/0 |        Yes |       jdk-17.0.15+6_adopt|
|        x64|        linux |  04-16-2025 |               2/0 |        Yes |       jdk-17.0.15+6_adopt|
|        x64|      windows |  04-16-2025 |               2/0 |        Yes |       jdk-17.0.15+6_adopt|
|        arm|        linux |  04-16-2025 |               7/0 |        Yes |       jdk-17.0.15+6_adopt|
|        x64|          mac |  04-17-2025 |               2/1 |        Yes |       jdk-17.0.15+6_adopt|
|    riscv64|        linux |  04-20-2025 |               7/4 |        Yes |       jdk-17.0.15+6_adopt|
|        x64| alpine-linux |  04-20-2025 |               7/4 |        Yes |       jdk-17.0.15+6_adopt|
|    ppc64le|        linux |  04-22-2025 |               7/6 |        Yes |       jdk-17.0.15+6_adopt|
|      s390x|        linux |  04-23-2025 |               7/7 |        Yes |       jdk-17.0.15+6_adopt|
|        x32|      windows |  04-23-2025 |               7/7 |        Yes |       jdk-17.0.15+6_adopt|
|      ppc64|          aix |  04-24-2025 |               7/8 |         No |       jdk-17.0.15+6_adopt|

On-Time 11(91%)  Late: 1(8%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-21.0.7-ga| Wed Apr  9 19:45:47 UTC 2025 | Wed Apr  9 20:05:30 UTC 2025 |                 0 |
|        jdk-21.0.7+6_adopt| Tue Apr 15 21:10:05 UTC 2025 | Tue Apr 15 21:10:06 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|          mac |  04-16-2025 |               2/0 |        Yes |        jdk-21.0.7+6_adopt|
|        x64|          mac |  04-16-2025 |               2/0 |        Yes |        jdk-21.0.7+6_adopt|
|        x64|        linux |  04-16-2025 |               2/0 |        Yes |        jdk-21.0.7+6_adopt|
|    aarch64|        linux |  04-17-2025 |               2/1 |        Yes |        jdk-21.0.7+6_adopt|
|      s390x|        linux |  04-18-2025 |               7/2 |        Yes |        jdk-21.0.7+6_adopt|
|        x64| alpine-linux |  04-18-2025 |               7/2 |        Yes |        jdk-21.0.7+6_adopt|
|        x64|      windows |  04-20-2025 |               2/4 |         No |        jdk-21.0.7+6_adopt|
|    aarch64| alpine-linux |  04-20-2025 |               7/4 |        Yes |        jdk-21.0.7+6_adopt|
|    ppc64le|        linux |  04-22-2025 |               7/6 |        Yes |        jdk-21.0.7+6_adopt|
|      ppc64|          aix |  04-23-2025 |               7/7 |        Yes |        jdk-21.0.7+6_adopt|
|    riscv64|        linux |  04-23-2025 |               7/7 |        Yes |        jdk-21.0.7+6_adopt|
|    aarch64|      windows |  04-25-2025 |               7/9 |         No |        jdk-21.0.7+6_adopt|

On-Time 10(83%)  Late: 2(16%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-24.0.1-ga| Wed Mar  5 07:19:53 UTC 2025 | Tue Apr 15 17:26:17 UTC 2025 |               -41 |
|        jdk-24.0.1+9_adopt| Tue Apr 15 18:26:38 UTC 2025 | Tue Apr 15 18:26:39 UTC 2025 |                 0 |

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|          mac |  04-16-2025 |               2/0 |        Yes |        jdk-24.0.1+9_adopt|
|        x64|        linux |  04-16-2025 |               2/1 |        Yes |        jdk-24.0.1+9_adopt|
|    aarch64|        linux |  04-16-2025 |               2/1 |        Yes |        jdk-24.0.1+9_adopt|
|    aarch64|          mac |  04-17-2025 |               2/2 |        Yes |        jdk-24.0.1+9_adopt|
|        x64|      windows |  04-20-2025 |               2/4 |         No |        jdk-24.0.1+9_adopt|
|      s390x|        linux |  04-20-2025 |               7/4 |        Yes |        jdk-24.0.1+9_adopt|
|    aarch64| alpine-linux |  04-20-2025 |               7/4 |        Yes |        jdk-24.0.1+9_adopt|
|    ppc64le|        linux |  04-22-2025 |               7/6 |        Yes |        jdk-24.0.1+9_adopt|
|        x64| alpine-linux |  04-23-2025 |               7/7 |        Yes |        jdk-24.0.1+9_adopt|
|    riscv64|        linux |  04-23-2025 |               7/7 |        Yes |        jdk-24.0.1+9_adopt|

On-Time 9(90%)  Late: 1(10%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-24.0.1-ga| Wed Mar  5 07:19:53 UTC 2025 | Tue Apr 15 17:26:17 UTC 2025 |               -41 |
|      jdk-24.0.1+9.1_adopt| Wed Apr 23 09:14:08 UTC 2025 | Wed Apr 23 09:15:21 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|      ppc64|          aix |  04-28-2025 |               7/5 |        Yes |      jdk-24.0.1+9.1_adopt|

On-Time 1(100%)  Late: 0(0%)


</details>

<details><summary>March 2025</summary>

We were not able to release ppc64 AIX during this cycle due to missing functionality upstream (details in the [triage issue](https://github.com/adoptium/aqa-tests/issues/6051#issuecomment-2735152381)).

We did not release aarch64 Windows during this cycle also due to issues where the platform hung during the jdk_lang test target, details [here](https://github.com/adoptium/temurin/issues/76#issuecomment-2766368095).

GA announcement made on Tuesday, March 18 (9:30am EDT / 1:30pm UTC).  GA TCK material was available to the temurin-compliance project on Tuesday March 18 (3pm EDT / 7pm UTC). We made the decision to manually launch the pipelines ahead of the ga tag showing up since they are often late at tagging the upstream repository.  This was a good decision, as the upstream repository was only tagged on March 20th.  The scorecard code starts 'counting' when the official tag was applied.  The scores below are manually adjusted to use when the TCK material was available, meaning the earliest possible time we could start running those pipelines.

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|                 jdk-24-ga| Thu Mar 20 00:00:00 UTC 2025 | Thu Mar 20 00:00:00 UTC 2025 |                 0 |
|           jdk-24+36_adopt| Tue Mar 18 00:07:00 UTC 2025 | Tue Mar 18 00:07:00 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|        linux |  03-20-2025 |               2/2 |        Yes |           jdk-24+36_adopt|
|    aarch64| alpine-linux |  03-20-2025 |               7/2 |        Yes |           jdk-24+36_adopt|
|    ppc64le|        linux |  03-20-2025 |               7/2 |        Yes |           jdk-24+36_adopt|
|    aarch64|          mac |  03-20-2025 |               2/2 |        Yes |           jdk-24+36_adopt|
|        x64| alpine-linux |  03-20-2025 |               7/2 |        Yes |           jdk-24+36_adopt|
|        x64|        linux |  03-20-2025 |               2/2 |        Yes |           jdk-24+36_adopt|
|        x64|          mac |  03-20-2025 |               2/2 |        Yes |           jdk-24+36_adopt|
|    riscv64|        linux |  03-21-2025 |               7/3 |        Yes |           jdk-24+36_adopt|
|      s390x|        linux |  03-21-2025 |               7/3 |        Yes |           jdk-24+36_adopt|
|        x64|      windows |  03-24-2025 |               2/6 |         No |           jdk-24+36_adopt|

On-Time 9(90%)  Late: 1(10%)

</details>

<details><summary>January 2025</summary>

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u442-ga| Sat Jan 11 20:43:15 UTC 2025 | Wed Jan 22 01:12:22 UTC 2025 |               -10 |
|        jdk8u442-b06_adopt| Wed Jan 22 01:16:36 UTC 2025 | Wed Jan 22 01:16:36 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|        linux |  01-23-2025 |               2/1 |        Yes |        jdk8u442-b06_adopt|
|        x64|      windows |  01-23-2025 |               2/1 |        Yes |        jdk8u442-b06_adopt|
|        x64|        linux |  01-23-2025 |               2/1 |        Yes |        jdk8u442-b06_adopt|
|        x64|          mac |  01-23-2025 |               2/1 |        Yes |        jdk8u442-b06_adopt|
|    ppc64le|        linux |  01-24-2025 |               7/2 |        Yes |        jdk8u442-b06_adopt|
|        x64| alpine-linux |  01-27-2025 |               7/5 |        Yes |        jdk8u442-b06_adopt|
|    sparcv9|      solaris |  01-28-2025 |               7/6 |        Yes |        jdk8u442-b06_adopt|
|        x64|      solaris |  01-29-2025 |               7/7 |        Yes |        jdk8u442-b06_adopt|
|        x32|      windows |  01-30-2025 |               7/8 |         No |        jdk8u442-b06_adopt|
|        arm|        linux |  01-30-2025 |               7/8 |         No | jdk8u442-b06-aarch32-20250125_adopt|
|      ppc64|          aix |  01-30-2025 |               7/8 |         No |        jdk8u442-b06_adopt|

On-Time 8(72%)  Late: 3(27%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-11.0.26-ga| Sat Jan 11 18:24:07 UTC 2025 | Wed Jan 22 01:13:21 UTC 2025 |               -10 |
|       jdk-11.0.26+4_adopt| Wed Jan 22 01:10:48 UTC 2025 | Wed Jan 22 01:10:49 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    ppc64le|        linux |  01-23-2025 |               7/1 |        Yes |       jdk-11.0.26+4_adopt|
|        x64|          mac |  01-23-2025 |               2/1 |        Yes |       jdk-11.0.26+4_adopt|
|    aarch64|          mac |  01-23-2025 |               2/1 |        Yes |       jdk-11.0.26+4_adopt|
|    aarch64|        linux |  01-23-2025 |               2/1 |        Yes |       jdk-11.0.26+4_adopt|
|        x64|      windows |  01-23-2025 |               2/1 |        Yes |       jdk-11.0.26+4_adopt|
|        x64|        linux |  01-24-2025 |               2/2 |        Yes |       jdk-11.0.26+4_adopt|
|        arm|        linux |  01-24-2025 |               7/2 |        Yes |       jdk-11.0.26+4_adopt|
|        x64| alpine-linux |  01-28-2025 |               7/6 |        Yes |       jdk-11.0.26+4_adopt|
|      s390x|        linux |  01-29-2025 |               7/7 |        Yes |       jdk-11.0.26+4_adopt|
|      ppc64|          aix |  01-30-2025 |               7/8 |         No |       jdk-11.0.26+4_adopt|
|        x32|      windows |  01-30-2025 |               7/8 |         No |       jdk-11.0.26+4_adopt|


On-Time 9(82%)  Late: 2(18%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-17.0.14-ga| Sat Jan  4 20:25:18 UTC 2025 | Sat Jan  4 20:44:56 UTC 2025 |                 0 |
|       jdk-17.0.14+7_adopt| Tue Jan 21 22:43:31 UTC 2025 | Tue Jan 21 22:43:31 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|      windows |  01-23-2025 |               2/1 |        Yes |       jdk-17.0.14+7_adopt|
|    aarch64|          mac |  01-23-2025 |               2/1 |        Yes |       jdk-17.0.14+7_adopt|
|    ppc64le|        linux |  01-23-2025 |               7/1 |        Yes |       jdk-17.0.14+7_adopt|
|        x64|          mac |  01-23-2025 |               2/1 |        Yes |       jdk-17.0.14+7_adopt|
|    aarch64|        linux |  01-24-2025 |               2/2 |        Yes |       jdk-17.0.14+7_adopt|
|        arm|        linux |  01-24-2025 |               7/2 |        Yes |       jdk-17.0.14+7_adopt|
|        x64|        linux |  01-24-2025 |               2/2 |        Yes |       jdk-17.0.14+7_adopt|
|      s390x|        linux |  01-24-2025 |               7/2 |        Yes |       jdk-17.0.14+7_adopt|
|        x64| alpine-linux |  01-27-2025 |               7/5 |        Yes |       jdk-17.0.14+7_adopt|
|        x32|      windows |  01-27-2025 |               7/5 |        Yes |       jdk-17.0.14+7_adopt|
|    riscv64|        linux |  01-27-2025 |               7/5 |        Yes |       jdk-17.0.14+7_adopt|
|      ppc64|          aix |  01-29-2025 |               7/7 |        Yes |       jdk-17.0.14+7_adopt|

On-Time 12(100%)  Late: 0(0%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-21.0.6-ga| Sat Jan  4 20:22:12 UTC 2025 | Sat Jan  4 20:43:26 UTC 2025 |                 0 |
|        jdk-21.0.6+7_adopt| Tue Jan 21 22:10:51 UTC 2025 | Tue Jan 21 22:10:51 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|          mac |  01-22-2025 |               2/0 |        Yes |        jdk-21.0.6+7_adopt|
|        x64|      windows |  01-23-2025 |               2/1 |        Yes |        jdk-21.0.6+7_adopt|
|        x64|        linux |  01-23-2025 |               2/1 |        Yes |        jdk-21.0.6+7_adopt|
|        x64|          mac |  01-23-2025 |               2/1 |        Yes |        jdk-21.0.6+7_adopt|
|    aarch64|        linux |  01-24-2025 |               2/2 |        Yes |        jdk-21.0.6+7_adopt|
|    ppc64le|        linux |  01-24-2025 |               7/2 |        Yes |        jdk-21.0.6+7_adopt|
|      ppc64|          aix |  01-24-2025 |               7/2 |        Yes |        jdk-21.0.6+7_adopt|
|      s390x|        linux |  01-24-2025 |               7/2 |        Yes |        jdk-21.0.6+7_adopt|
|        x64| alpine-linux |  01-27-2025 |               7/5 |        Yes |        jdk-21.0.6+7_adopt|
|    aarch64| alpine-linux |  01-27-2025 |               7/5 |        Yes |        jdk-21.0.6+7_adopt|
|    riscv64|        linux |  01-27-2025 |               7/5 |        Yes |        jdk-21.0.6+7_adopt|
|    aarch64|      windows |  01-28-2025 |               7/6 |        Yes |        jdk-21.0.6+7_adopt|

On-Time 12(100%)  Late: 0(0%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-23.0.2-ga| Fri Nov 29 08:15:42 UTC 2024 | Tue Jan 21 19:01:26 UTC 2025 |               -53 |
|        jdk-23.0.2+7_adopt| Wed Jan 22 11:42:02 UTC 2025 | Wed Jan 22 11:42:03 UTC 2025 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  01-23-2025 |               2/1 |        Yes |        jdk-23.0.2+7_adopt|
|        x64|      windows |  01-24-2025 |               2/1 |        Yes |        jdk-23.0.2+7_adopt|
|    aarch64|        linux |  01-24-2025 |               2/1 |        Yes |        jdk-23.0.2+7_adopt|
|    aarch64|          mac |  01-24-2025 |               2/2 |        Yes |        jdk-23.0.2+7_adopt|
|        x64|          mac |  01-24-2025 |               2/2 |        Yes |        jdk-23.0.2+7_adopt|
|    ppc64le|        linux |  01-27-2025 |               7/4 |        Yes |        jdk-23.0.2+7_adopt|
|    riscv64|        linux |  01-28-2025 |               7/6 |        Yes |        jdk-23.0.2+7_adopt|
|        x64| alpine-linux |  01-29-2025 |               7/6 |        Yes |        jdk-23.0.2+7_adopt|
|    aarch64| alpine-linux |  01-29-2025 |               7/6 |        Yes |        jdk-23.0.2+7_adopt|
|      s390x|        linux |  01-29-2025 |               7/6 |        Yes |        jdk-23.0.2+7_adopt|
|    aarch64|      windows |  01-30-2025 |               7/8 |         No |        jdk-23.0.2+7_adopt|
|      ppc64|          aix |  01-30-2025 |               7/8 |         No |        jdk-23.0.2+7_adopt|

On-Time 10(83%)  Late: 2(16%)

</details>

<details><summary>October 2024</summary>

Notes: No dry-run done for this release plus 3 people leave for week 2 to speak at OCX.  Several build failures in initial pipelines, new platforms added (win aarch64).

| Release activity | Score (% within target) | Days Over Target | Days Under Target | Notes|
| --- | --- | --- | --- | --- |
| jdk8u432  | On-Time 6(60%)  Late: 4(40%)  |  12  |  5 | ppc64_aix broken upstream [JDK-8342822](https://bugs.openjdk.org/browse/JDK-8342822) no release until January  | 
| jdk-11.0.25  | On-Time 9(81%)  Late: 2(18%)  |   6  |  7  | | 
| jdk-17.0.13 | On-Time 10(83%)  Late: 2(16%) |    7 |  20  |  | 
| jdk-21.0.5  | On-Time 11(91%)  Late: 1(8%) |  3   |  27  | | 
| jdk-23.0.1  | On-Time 11(91%)  Late: 1(8%) |   3  |  7  |  | 

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u432-ga| Sat Oct  5 01:14:08 UTC 2024 | Wed Oct 16 15:13:28 UTC 2024 |               -11 |
|        jdk8u432-b06_adopt| Wed Oct 16 15:16:02 UTC 2024 | Wed Oct 16 15:16:02 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  10-18-2024 |               2/1 |        Yes |        jdk8u432-b06_adopt|
|    aarch64|        linux |  10-18-2024 |               2/2 |        Yes |        jdk8u432-b06_adopt|
|        x64|          mac |  10-21-2024 |               2/4 |         No |        jdk8u432-b06_adopt|
|        x64|      windows |  10-21-2024 |               2/5 |         No |        jdk8u432-b06_adopt|
|    ppc64le|        linux |  10-23-2024 |               7/6 |        Yes |        jdk8u432-b06_adopt|
|        x32|      windows |  10-23-2024 |               7/6 |        Yes |        jdk8u432-b06_adopt|
|        x64| alpine-linux |  10-23-2024 |               7/6 |        Yes |        jdk8u432-b06_adopt|
|        arm|        linux |  10-23-2024 |               7/6 |        Yes | jdk8u432-b06-aarch32-20241016_adopt|
|    sparcv9|      solaris |  10-25-2024 |               7/8 |         No |        jdk8u432-b06_adopt|
|        x64|      solaris |  10-30-2024 |              7/13 |         No |        jdk8u432-b06_adopt|

On-Time 6(60%)  Late: 4(40%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-11.0.25-ga| Thu Oct 10 14:24:35 UTC 2024 | Thu Oct 10 14:30:30 UTC 2024 |                 0 |
|       jdk-11.0.25+9_adopt| Tue Oct 15 21:08:56 UTC 2024 | Tue Oct 15 21:08:57 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|      windows |  10-17-2024 |               2/1 |        Yes |       jdk-11.0.25+9_adopt|
|        x64|        linux |  10-17-2024 |               2/1 |        Yes |       jdk-11.0.25+9_adopt|
|    aarch64|        linux |  10-17-2024 |               2/1 |        Yes |       jdk-11.0.25+9_adopt|
|        x64|          mac |  10-18-2024 |               2/2 |        Yes |       jdk-11.0.25+9_adopt|
|    ppc64le|        linux |  10-21-2024 |               7/5 |        Yes |       jdk-11.0.25+9_adopt|
|      ppc64|          aix |  10-22-2024 |               7/6 |        Yes |       jdk-11.0.25+9_adopt|
|      s390x|        linux |  10-22-2024 |               7/6 |        Yes |       jdk-11.0.25+9_adopt|
|        arm|        linux |  10-23-2024 |               7/7 |        Yes |       jdk-11.0.25+9_adopt|
|        x64| alpine-linux |  10-23-2024 |               7/7 |        Yes |       jdk-11.0.25+9_adopt|
|    aarch64|          mac |  10-23-2024 |               2/7 |         No |       jdk-11.0.25+9_adopt|
|        x32|      windows |  10-24-2024 |               7/8 |         No |       jdk-11.0.25+9_adopt|

On-Time 9(81%)  Late: 2(18%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-17.0.13-ga| Thu Oct 10 14:01:59 UTC 2024 | Thu Oct 10 14:21:15 UTC 2024 |                 0 |
|      jdk-17.0.13+11_adopt| Tue Oct 15 21:43:33 UTC 2024 | Tue Oct 15 21:43:33 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|        linux |  10-17-2024 |               2/1 |        Yes |      jdk-17.0.13+11_adopt|
|    riscv64|        linux |  10-17-2024 |               7/1 |        Yes |      jdk-17.0.13+11_adopt|
|        x64| alpine-linux |  10-17-2024 |               7/1 |        Yes |      jdk-17.0.13+11_adopt|
|        x64|        linux |  10-17-2024 |               2/1 |        Yes |      jdk-17.0.13+11_adopt|
|        x64|          mac |  10-18-2024 |               2/2 |        Yes |      jdk-17.0.13+11_adopt|
|    aarch64|          mac |  10-21-2024 |               2/5 |         No |      jdk-17.0.13+11_adopt|
|    ppc64le|        linux |  10-21-2024 |               7/5 |        Yes |      jdk-17.0.13+11_adopt|
|        arm|        linux |  10-21-2024 |               7/5 |        Yes |      jdk-17.0.13+11_adopt|
|      ppc64|          aix |  10-21-2024 |               7/5 |        Yes |      jdk-17.0.13+11_adopt|
|        x64|      windows |  10-22-2024 |               2/6 |         No |      jdk-17.0.13+11_adopt|
|        x32|      windows |  10-23-2024 |               7/7 |        Yes |      jdk-17.0.13+11_adopt|
|      s390x|        linux |  10-23-2024 |               7/7 |        Yes |      jdk-17.0.13+11_adopt|

On-Time 10(83%)  Late: 2(16%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-21.0.5-ga| Fri Oct 11 19:42:42 UTC 2024 | Fri Oct 11 19:44:18 UTC 2024 |                 0 |
|       jdk-21.0.5+11_adopt| Tue Oct 15 21:11:32 UTC 2024 | Tue Oct 15 21:11:32 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|        linux |  10-16-2024 |               2/0 |        Yes |       jdk-21.0.5+11_adopt|
|        x64|          mac |  10-16-2024 |               2/0 |        Yes |       jdk-21.0.5+11_adopt|
|        x64|        linux |  10-16-2024 |               2/0 |        Yes |       jdk-21.0.5+11_adopt|
|    aarch64| alpine-linux |  10-17-2024 |               7/1 |        Yes |       jdk-21.0.5+11_adopt|
|        x64| alpine-linux |  10-17-2024 |               7/1 |        Yes |       jdk-21.0.5+11_adopt|
|    riscv64|        linux |  10-17-2024 |               7/1 |        Yes |       jdk-21.0.5+11_adopt|
|    aarch64|          mac |  10-18-2024 |               2/2 |        Yes |       jdk-21.0.5+11_adopt|
|        x64|      windows |  10-21-2024 |               2/5 |         No |       jdk-21.0.5+11_adopt|
|    ppc64le|        linux |  10-21-2024 |               7/5 |        Yes |       jdk-21.0.5+11_adopt|
|      ppc64|          aix |  10-22-2024 |               7/6 |        Yes |       jdk-21.0.5+11_adopt|
|      s390x|        linux |  10-23-2024 |               7/7 |        Yes |       jdk-21.0.5+11_adopt|
|    aarch64|      windows |  10-23-2024 |               7/7 |        Yes |       jdk-21.0.5+11_adopt|

On-Time 11(91%)  Late: 1(8%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-23.0.1-ga| Mon Sep 30 05:51:47 UTC 2024 | Wed Oct 16 00:01:19 UTC 2024 |               -15 |
|       jdk-23.0.1+11_adopt| Wed Oct 16 13:03:29 UTC 2024 | Wed Oct 16 13:03:30 UTC 2024 |                 0 |

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|        linux |  10-17-2024 |               2/1 |        Yes |       jdk-23.0.1+11_adopt|
|        x64|          mac |  10-18-2024 |               2/2 |        Yes |       jdk-23.0.1+11_adopt|
|        x64|        linux |  10-18-2024 |               2/2 |        Yes |       jdk-23.0.1+11_adopt|
|    aarch64|          mac |  10-18-2024 |               2/2 |        Yes |       jdk-23.0.1+11_adopt|
|        x64| alpine-linux |  10-21-2024 |               7/4 |        Yes |       jdk-23.0.1+11_adopt|
|    riscv64|        linux |  10-21-2024 |               7/5 |        Yes |       jdk-23.0.1+11_adopt|
|        x64|      windows |  10-22-2024 |               2/5 |         No |       jdk-23.0.1+11_adopt|
|    ppc64le|        linux |  10-22-2024 |               7/6 |        Yes |       jdk-23.0.1+11_adopt|
|      s390x|        linux |  10-23-2024 |               7/7 |        Yes |       jdk-23.0.1+11_adopt|
|    aarch64| alpine-linux |  10-23-2024 |               7/7 |        Yes |       jdk-23.0.1+11_adopt|
|      ppc64|          aix |  10-24-2024 |               7/7 |        Yes |       jdk-23.0.1+11_adopt|
|    aarch64|      windows |  10-24-2024 |               7/7 |        Yes |       jdk-23.0.1+11_adopt|

On-Time 11(91%)  Late: 1(8%)

</details>

<details><summary>September 2024</summary>

The scorecards below were tabulated manually based on several factors including the GA announcement in the [openjdk mailing list](https://mail.openjdk.org/pipermail/jdk-dev/2024-September/009395.html) on Sept 17, 2024 (Tue Sep 17 13:27:49 UTC 2024), the availability of GA TCK material for JDK 23 on Sept 17, 2024 (20:11:00 UTC 2024), the change to the upstream branching strategy for feature releases (described by this [openjdk mailing list statement](https://mail.openjdk.org/pipermail/jdk-dev/2024-March/008834.html)), and the fact that our Adoptium mirror of the upstream update repository (which is only used for CPU releases, not Feature releases, but still contains tag information that could be useful to automate the calculation of these metrics was created after the September release activities completed.  Other notes, this was the first feature release where we had access to EA TCK material, which allowed the team to do dry-runs ahead of receiving the GA-ed TCK material, and definitely improved our delivery times. 

| Release activity | Score (% within target) | Days Over Target | Days Under Target | Notes|
| --- | --- | --- | --- | --- |
| jdk-23   | On-Time 11(100%)  Late: 0(0%)  |  0   |  41 |  | 


|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|                 jdk-23-ga| Tue Aug 20 15:57:04 UTC 2024 | Tue Sep 17 13:35:03 UTC 2024 |               -27 |
|           jdk-23+37 | Tue Sep  17 13:27:49 UTC 2024 (GA announce date) | Tue Sep  17 13:27:49 UTC 2024  |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  09-18-2024 |             2/1 |        Yes |           jdk-23+37 |
|        x64|      windows |  09-18-2024 |             2/1 |        Yes |           jdk-23+37 |
|        x64|          mac |  09-18-2024 |             2/1 |        Yes |           jdk-23+37 |
|    aarch64|        linux |  09-18-2024 |             2/1 |        Yes |           jdk-23+37 |
|    aarch64|          mac |  09-18-2024 |             2/1 |        Yes |           jdk-23+37 |
|    ppc64le|        linux |  09-18-2024 |             7/1 |        Yes |           jdk-23+37 |
|    aarch64| alpine-linux |  09-18-2024 |             7/1 |        Yes |           jdk-23+37 |
|        x64| alpine-linux |  09-18-2024 |             7/1 |        Yes |           jdk-23+37 |
|      ppc64|          aix |  09-18-2024 |             7/1 |        Yes |           jdk-23+37 |
|      s390x|        linux |  09-18-2024 |             7/1 |        Yes |           jdk-23+37 |
|    riscv64|        linux |  09-18-2024 |             7/1 |        Yes |           jdk-23+37 |

On-Time 11(100%)  Late: 0(0%)

</details>

<details><summary>July 2024</summary>

Notes: We were short-staffed this release with only 4-5 people working on the release for week 1 with RH PTO and a delayed start from MSFT (compared to April where there were ~10 people on release items in week 1).

| Release activity | Score (% within target) | Days Over Target | Days Under Target | Notes|
| --- | --- | --- | --- | --- |
| jdk8u422  | On-Time 10(90%)  Late: 1(10%)  |  2   |  5 | Respin of x64 macOS required due to signing error | 
| jdk-11.0.24  | On-Time 11(100%)  Late: 0(0%)  |   0  |  21  | | 
| jdk-17.0.12 | On-Time 12(100%)  Late: 0(0%) |    0 |  30  |  | 
| jdk-21.0.4  | On-Time 11(100%)  Late: 0(0%) |  0   |  24  | | 
| jdk-22.0.2  | On-Time 11(100%)  Late: 0(0%) |   0  |  25  |  | 

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u422-ga| Sat Jul  6 16:41:38 UTC 2024 | Wed Jul 24 15:35:34 UTC 2024 |               -17 |
|        jdk8u422-b05_adopt| Wed Jul 17 00:14:20 UTC 2024 | Wed Jul 17 00:14:20 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|          mac |  07-25-2024 |               2/8 |         No |        jdk8u422-b05_adopt|

On-Time 0(0%)  Late: 1(100%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u422-ga| Sat Jul  6 16:41:38 UTC 2024 | Wed Jul 24 15:35:34 UTC 2024 |               -17 |
|        jdk8u422-b05_adopt| Wed Jul 17 00:14:20 UTC 2024 | Wed Jul 17 00:14:20 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  07-18-2024 |               2/1 |        Yes |        jdk8u422-b05_adopt|
|    aarch64|        linux |  07-19-2024 |               2/2 |        Yes |        jdk8u422-b05_adopt|
|        x64|          mac |  07-19-2024 |               2/2 |        Yes |        jdk8u422-b05_adopt|
|        x64|      windows |  07-19-2024 |               2/2 |        Yes |        jdk8u422-b05_adopt|
|    ppc64le|        linux |  07-22-2024 |               7/5 |        Yes |        jdk8u422-b05_adopt|
|        x32|      windows |  07-23-2024 |               7/6 |        Yes |        jdk8u422-b05_adopt|
|        x64| alpine-linux |  07-23-2024 |               7/6 |        Yes |        jdk8u422-b05_adopt|
|      ppc64|          aix |  07-24-2024 |               7/7 |        Yes |        jdk8u422-b05_adopt|
|        arm|        linux |  07-24-2024 |               7/7 |        Yes | jdk8u422-b05-aarch32-20240718_adopt|
|    sparcv9|      solaris |  07-24-2024 |               7/7 |        Yes |        jdk8u422-b05_adopt|
|        x64|      solaris |  07-26-2024 |               7/9 |         No |        jdk8u422-b05_adopt|

On-Time 10(90%)  Late: 1(9%)

--- 

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-11.0.24-ga| Tue Jul  9 08:41:55 UTC 2024 | Tue Jul 16 08:44:32 UTC 2024 |                -7 |
|       jdk-11.0.24+8_adopt| Tue Jul 16 22:07:28 UTC 2024 | Tue Jul 16 22:07:28 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  07-17-2024 |               2/0 |        Yes |       jdk-11.0.24+8_adopt|
|    aarch64|        linux |  07-18-2024 |               2/1 |        Yes |       jdk-11.0.24+8_adopt|
|        x64|      windows |  07-18-2024 |               2/1 |        Yes |       jdk-11.0.24+8_adopt|
|        x64|          mac |  07-18-2024 |               2/1 |        Yes |       jdk-11.0.24+8_adopt|
|    aarch64|          mac |  07-18-2024 |               2/1 |        Yes |       jdk-11.0.24+8_adopt|
|        x64| alpine-linux |  07-18-2024 |               7/1 |        Yes |       jdk-11.0.24+8_adopt|
|    ppc64le|        linux |  07-19-2024 |               7/2 |        Yes |       jdk-11.0.24+8_adopt|
|      s390x|        linux |  07-23-2024 |               7/6 |        Yes |       jdk-11.0.24+8_adopt|
|        x32|      windows |  07-23-2024 |               7/6 |        Yes |       jdk-11.0.24+8_adopt|
|        arm|        linux |  07-23-2024 |               7/6 |        Yes |       jdk-11.0.24+8_adopt|
|      ppc64|          aix |  07-23-2024 |               7/6 |        Yes |       jdk-11.0.24+8_adopt|

On-Time 11(100%)  Late: 0(0%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-17.0.12-ga| Tue Jul  9 08:19:46 UTC 2024 | Mon Jul 15 20:58:35 UTC 2024 |                -6 |
|       jdk-17.0.12+7_adopt| Tue Jul 16 21:42:21 UTC 2024 | Tue Jul 16 21:42:21 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  07-17-2024 |               2/0 |        Yes |       jdk-17.0.12+7_adopt|
|        x64|          mac |  07-17-2024 |               2/0 |        Yes |       jdk-17.0.12+7_adopt|
|    aarch64|          mac |  07-17-2024 |               2/0 |        Yes |       jdk-17.0.12+7_adopt|
|    aarch64|        linux |  07-18-2024 |               2/1 |        Yes |       jdk-17.0.12+7_adopt|
|        x64|      windows |  07-18-2024 |               2/1 |        Yes |       jdk-17.0.12+7_adopt|
|    ppc64le|        linux |  07-19-2024 |               7/2 |        Yes |       jdk-17.0.12+7_adopt|
|        x64| alpine-linux |  07-19-2024 |               7/2 |        Yes |       jdk-17.0.12+7_adopt|
|    riscv64|        linux |  07-19-2024 |               7/2 |        Yes |       jdk-17.0.12+7_adopt|
|      s390x|        linux |  07-22-2024 |               7/5 |        Yes |       jdk-17.0.12+7_adopt|
|        arm|        linux |  07-22-2024 |               7/5 |        Yes |       jdk-17.0.12+7_adopt|
|        x32|      windows |  07-22-2024 |               7/5 |        Yes |       jdk-17.0.12+7_adopt|
|      ppc64|          aix |  07-23-2024 |               7/6 |        Yes |       jdk-17.0.12+7_adopt|

On-Time 12(100%)  Late: 0(0%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-21.0.4-ga| Tue Jul  9 08:07:16 UTC 2024 | Tue Jul 16 08:39:31 UTC 2024 |                -7 |
|        jdk-21.0.4+7_adopt| Tue Jul 16 22:10:05 UTC 2024 | Tue Jul 16 22:10:05 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  07-17-2024 |               2/0 |        Yes |        jdk-21.0.4+7_adopt|
|    aarch64|        linux |  07-18-2024 |               2/1 |        Yes |        jdk-21.0.4+7_adopt|
|    aarch64| alpine-linux |  07-18-2024 |               7/1 |        Yes |        jdk-21.0.4+7_adopt|
|        x64| alpine-linux |  07-18-2024 |               7/1 |        Yes |        jdk-21.0.4+7_adopt|
|        x64|          mac |  07-19-2024 |               2/2 |        Yes |        jdk-21.0.4+7_adopt|
|    riscv64|        linux |  07-19-2024 |               7/2 |        Yes |        jdk-21.0.4+7_adopt|
|        x64|      windows |  07-19-2024 |               2/2 |        Yes |        jdk-21.0.4+7_adopt|
|    aarch64|          mac |  07-19-2024 |               2/2 |        Yes |        jdk-21.0.4+7_adopt|
|    ppc64le|        linux |  07-22-2024 |               7/5 |        Yes |        jdk-21.0.4+7_adopt|
|      s390x|        linux |  07-22-2024 |               7/5 |        Yes |        jdk-21.0.4+7_adopt|
|      ppc64|          aix |  07-24-2024 |               7/7 |        Yes |        jdk-21.0.4+7_adopt|

On-Time 11(100%)  Late: 0(0%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-22.0.2-ga| Tue Jun  4 16:47:50 UTC 2024 | Tue Jul 16 19:50:37 UTC 2024 |               -42 |
|        jdk-22.0.2+9_adopt| Tue Jul 16 21:58:15 UTC 2024 | Tue Jul 16 21:58:15 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  07-17-2024 |               2/0 |        Yes |        jdk-22.0.2+9_adopt|
|    aarch64| alpine-linux |  07-18-2024 |               7/1 |        Yes |        jdk-22.0.2+9_adopt|
|        x64| alpine-linux |  07-18-2024 |               7/1 |        Yes |        jdk-22.0.2+9_adopt|
|    aarch64|        linux |  07-18-2024 |               2/1 |        Yes |        jdk-22.0.2+9_adopt|
|    aarch64|          mac |  07-19-2024 |               2/2 |        Yes |        jdk-22.0.2+9_adopt|
|      ppc64|          aix |  07-19-2024 |               7/2 |        Yes |        jdk-22.0.2+9_adopt|
|        x64|      windows |  07-19-2024 |               2/2 |        Yes |        jdk-22.0.2+9_adopt|
|        x64|          mac |  07-19-2024 |               2/2 |        Yes |        jdk-22.0.2+9_adopt|
|    riscv64|        linux |  07-22-2024 |               7/5 |        Yes |        jdk-22.0.2+9_adopt|
|      s390x|        linux |  07-22-2024 |               7/5 |        Yes |        jdk-22.0.2+9_adopt|
|    ppc64le|        linux |  07-23-2024 |               7/6 |        Yes |        jdk-22.0.2+9_adopt|

On-Time 11(100%)  Late: 0(0%)

---

</details>

<details><summary>April 2024</summary>

| Release activity | Score (% within target) | Days Over Target | Days Under Target | Notes|
| --- | --- | --- | --- | --- |
| jdk8u412  | On-Time 11(100%)  Late: 0(0%)  | 0   | 16  | | 
| jdk-11.0.23  | On-Time 11(100%)  Late: 0(0%)  | 0   | 19  | | 
| jdk-17.0.11 | On-Time 11(100%)  Late: 0(0%)  | 0   | 26  |  | 
| jdk-21.0.3  | On-Time 11(100%)  Late: 0(0%)  | 0   | 22  | | 
| jdk-22.0.1  | On-Time 9(90%)  Late: 1(10%)  | 2   | 18  | s390x built from jdk-22.0.1.1+1_adopt tag / patch destined for upstream | 

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u412-ga| Sun Apr  7 02:50:07 UTC 2024 | Wed Apr 17 00:29:09 UTC 2024 |                -9 |
|        jdk8u412-b08_adopt| Wed Apr 17 01:14:23 UTC 2024 | Wed Apr 17 01:14:23 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  04-18-2024 |               2/1 |        Yes |        jdk8u412-b08_adopt|
|        x64|      windows |  04-18-2024 |               2/1 |        Yes |        jdk8u412-b08_adopt|
|    aarch64|        linux |  04-18-2024 |               2/1 |        Yes |        jdk8u412-b08_adopt|
|        x64|          mac |  04-19-2024 |               2/2 |        Yes |        jdk8u412-b08_adopt|
|    ppc64le|        linux |  04-20-2024 |               7/3 |        Yes |        jdk8u412-b08_adopt|
|        x64|      solaris |  04-22-2024 |               7/5 |        Yes |        jdk8u412-b08_adopt|
|        x64| alpine-linux |  04-22-2024 |               7/5 |        Yes |        jdk8u412-b08_adopt|
|    sparcv9|      solaris |  04-22-2024 |               7/5 |        Yes |        jdk8u412-b08_adopt|
|      ppc64|          aix |  04-23-2024 |               7/6 |        Yes |        jdk8u412-b08_adopt|
|        arm|        linux |  04-23-2024 |               7/6 |        Yes | jdk8u412-b08-aarch32-20240419_adopt|
|        x32|      windows |  04-24-2024 |               7/6 |        Yes |        jdk8u412-b08_adopt|

On-Time 11(100%)  Late: 0(0%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-11.0.23-ga| Mon Apr  8 05:38:38 UTC 2024 | Mon Apr  8 05:40:58 UTC 2024 |                 0 |
|       jdk-11.0.23+9_adopt| Wed Apr 17 05:07:26 UTC 2024 | Wed Apr 17 05:07:26 UTC 2024 |                 0 |

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  04-18-2024 |               2/1 |        Yes |       jdk-11.0.23+9_adopt|
|    aarch64|        linux |  04-18-2024 |               2/1 |        Yes |       jdk-11.0.23+9_adopt|
|    aarch64|          mac |  04-18-2024 |               2/1 |        Yes |       jdk-11.0.23+9_adopt|
|        x64|      windows |  04-18-2024 |               2/1 |        Yes |       jdk-11.0.23+9_adopt|
|    ppc64le|        linux |  04-19-2024 |               7/2 |        Yes |       jdk-11.0.23+9_adopt|
|        x64|          mac |  04-20-2024 |               2/2 |        Yes |       jdk-11.0.23+9_adopt|
|      s390x|        linux |  04-20-2024 |               7/3 |        Yes |       jdk-11.0.23+9_adopt|
|        x32|      windows |  04-22-2024 |               7/5 |        Yes |       jdk-11.0.23+9_adopt|
|      ppc64|          aix |  04-22-2024 |               7/5 |        Yes |       jdk-11.0.23+9_adopt|
|        arm|        linux |  04-23-2024 |               7/6 |        Yes |       jdk-11.0.23+9_adopt|
|        x64| alpine-linux |  04-23-2024 |               7/6 |        Yes |       jdk-11.0.23+9_adopt|

On-Time 11(100%)  Late: 0(0%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-17.0.11-ga| Mon Apr  8 06:17:50 UTC 2024 | Mon Apr  8 06:19:18 UTC 2024 |                 0 |
|       jdk-17.0.11+9_adopt| Wed Apr 17 05:43:04 UTC 2024 | Wed Apr 17 05:43:04 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|        linux |  04-18-2024 |               2/1 |        Yes |       jdk-17.0.11+9_adopt|
|    aarch64|          mac |  04-18-2024 |               2/1 |        Yes |       jdk-17.0.11+9_adopt|
|        x64|          mac |  04-18-2024 |               2/1 |        Yes |       jdk-17.0.11+9_adopt|
|        x64|        linux |  04-18-2024 |               2/1 |        Yes |       jdk-17.0.11+9_adopt|
|        x64|      windows |  04-18-2024 |               2/1 |        Yes |       jdk-17.0.11+9_adopt|
|    ppc64le|        linux |  04-19-2024 |               7/2 |        Yes |       jdk-17.0.11+9_adopt|
|        x64| alpine-linux |  04-19-2024 |               7/2 |        Yes |       jdk-17.0.11+9_adopt|
|      s390x|        linux |  04-20-2024 |               7/3 |        Yes |       jdk-17.0.11+9_adopt|
|        x32|      windows |  04-21-2024 |               7/4 |        Yes |       jdk-17.0.11+9_adopt|
|        arm|        linux |  04-22-2024 |               7/5 |        Yes |       jdk-17.0.11+9_adopt|
|      ppc64|          aix |  04-22-2024 |               7/5 |        Yes |       jdk-17.0.11+9_adopt|

On-Time 11(100%)  Late: 0(0%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-21.0.3-ga| Mon Apr  8 06:22:11 UTC 2024 | Mon Apr  8 06:23:22 UTC 2024 |                 0 |
|        jdk-21.0.3+9_adopt| Wed Apr 17 06:10:32 UTC 2024 | Wed Apr 17 06:10:32 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|      windows |  04-18-2024 |               2/1 |        Yes |        jdk-21.0.3+9_adopt|
|        x64|        linux |  04-18-2024 |               2/1 |        Yes |        jdk-21.0.3+9_adopt|
|    aarch64|        linux |  04-18-2024 |               2/1 |        Yes |        jdk-21.0.3+9_adopt|
|    aarch64|          mac |  04-19-2024 |               2/2 |        Yes |        jdk-21.0.3+9_adopt|
|        x64|          mac |  04-19-2024 |               2/2 |        Yes |        jdk-21.0.3+9_adopt|
|      s390x|        linux |  04-20-2024 |               7/3 |        Yes |        jdk-21.0.3+9_adopt|
|        x64| alpine-linux |  04-20-2024 |               7/3 |        Yes |        jdk-21.0.3+9_adopt|
|    aarch64| alpine-linux |  04-20-2024 |               7/3 |        Yes |        jdk-21.0.3+9_adopt|
|    ppc64le|        linux |  04-20-2024 |               7/3 |        Yes |        jdk-21.0.3+9_adopt|
|    riscv64|        linux |  04-22-2024 |               7/5 |        Yes |        jdk-21.0.3+9_adopt|
|      ppc64|          aix |  04-23-2024 |               7/6 |        Yes |        jdk-21.0.3+9_adopt|

On-Time 11(100%)  Late: 0(0%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-22.0.1-ga| Tue Mar 12 10:30:23 UTC 2024 | Wed Apr 17 16:47:21 UTC 2024 |               -36 |
|        jdk-22.0.1+8_adopt| Wed Apr 17 17:58:20 UTC 2024 | Wed Apr 17 17:58:21 UTC 2024 |                 0 |
|           jdk-22.0.1.1-ga| Wed Apr 24 00:00:00 UTC 2024 | Wed Apr 24 00:00:00 UTC 2024 |                 0 |
|      jdk-22.0.1.1+1_adopt| Fri Apr 19 08:46:01 UTC 2024 | Fri Apr 19 08:47:43 UTC 2024 |                 0 |

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|        linux |  04-19-2024 |               2/1 |        Yes |        jdk-22.0.1+8_adopt|
|        x64|        linux |  04-19-2024 |               2/1 |        Yes |        jdk-22.0.1+8_adopt|
|    aarch64|          mac |  04-19-2024 |               2/1 |        Yes |        jdk-22.0.1+8_adopt|
|        x64|      windows |  04-20-2024 |               2/2 |        Yes |        jdk-22.0.1+8_adopt|
|    aarch64| alpine-linux |  04-20-2024 |               7/3 |        Yes |        jdk-22.0.1+8_adopt|
|        x64| alpine-linux |  04-20-2024 |               7/3 |        Yes |        jdk-22.0.1+8_adopt|
|        x64|          mac |  04-22-2024 |               2/4 |         No |        jdk-22.0.1+8_adopt|
|    riscv64|        linux |  04-22-2024 |               7/5 |        Yes |        jdk-22.0.1+8_adopt|
|    ppc64le|        linux |  04-23-2024 |               7/5 |        Yes |        jdk-22.0.1+8_adopt|
|      s390x|        linux |  04-23-2024 |               7/4 |        Yes |      jdk-22.0.1.1+1_adopt|

On-Time 9(90%)  Late: 1(10%)

</details>

<details><summary>March 2024</summary>

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|                 jdk-22-ga| Thu Mar 21 00:00:00 UTC 2024 | Thu Mar 21 00:00:00 UTC 2024 |                 0 |
|           jdk-22+36_adopt| Thu Mar 21 00:00:00 UTC 2024 | Thu Mar 21 00:00:00 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  03-20-2024 |               2/0 |        Yes |           jdk-22+36_adopt|
|    aarch64|        linux |  03-20-2024 |               2/0 |        Yes |           jdk-22+36_adopt|
|        x64| alpine-linux |  03-20-2024 |               7/0 |        Yes |           jdk-22+36_adopt|
|    aarch64| alpine-linux |  03-20-2024 |               7/0 |        Yes |           jdk-22+36_adopt|
|        x64|      windows |  03-20-2024 |               2/0 |        Yes |           jdk-22+36_adopt|
|        x64|          mac |  03-20-2024 |               2/0 |        Yes |           jdk-22+36_adopt|
|    aarch64|          mac |  03-20-2024 |               2/0 |        Yes |           jdk-22+36_adopt|
|    ppc64le|        linux |  03-21-2024 |               7/1 |        Yes |           jdk-22+36_adopt|
|      riscv|        linux |  03-28-2024 |               7/7 |        Yes |           jdk-22+36_adopt|
|      s390x|        linux |  paused     |               n/a |        n/a |           jdk-22+36_adopt|
|      ppc64|        aix   |  paused     |               n/a |        n/a |           jdk-22+36_adopt|

On-Time 9(100%)  Late: 0(0%)  Paused: 2

</details>

<details><summary>January 2024</summary>

| Release activity | Score (% within target) | Days Over Target | Days Under Target | Notes|
| --- | --- | --- | --- | --- |
| jdk8u402  | On-Time 10(90%)  Late: 1(10%)  | 3   |  9  |  | 
| jdk-11.0.22  |  On-Time 8(80%)  Late: 2(20%)  |  7  | 17  | x64 and aarch64 mac respins required |
| jdk-17.0.10 |  On-Time 10(100%)  Late: 0(0%) |   0 | 20  |    |
| jdk-21.0.2  |  On-Time 8(80%)  Late: 2(20%) |  5  | 9  |  |

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u402-ga| Thu Jan 11 01:53:23 UTC 2024 | Wed Jan 17 01:35:04 UTC 2024 |                -5 |
|        jdk8u402-b06_adopt| Wed Jan 17 01:14:12 UTC 2024 | Wed Jan 17 01:14:12 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  01-19-2024 |               2/2 |        Yes |        jdk8u402-b06_adopt|
|    ppc64le|        linux |  01-19-2024 |               7/2 |        Yes |        jdk8u402-b06_adopt|
|        x64|      windows |  01-19-2024 |               2/2 |        Yes |        jdk8u402-b06_adopt|
|        x64|          mac |  01-19-2024 |               2/2 |        Yes |        jdk8u402-b06_adopt|
|    aarch64|        linux |  01-23-2024 |               2/5 |         No |        jdk8u402-b06_adopt|
|        x64|      solaris |  01-23-2024 |               7/5 |        Yes |        jdk8u402-b06_adopt|
|        x32|      windows |  01-23-2024 |               7/6 |        Yes |        jdk8u402-b06_adopt|
|    sparcv9|      solaris |  01-23-2024 |               7/6 |        Yes |        jdk8u402-b06_adopt|
|        x64| alpine-linux |  01-24-2024 |               7/7 |        Yes |        jdk8u402-b06_adopt|
|        arm|        linux |  01-24-2024 |               7/7 |        Yes | jdk8u402-b06-aarch32-20240118_adopt|
|      ppc64|          aix |  01-24-2024 |               7/7 |        Yes |        jdk8u402-b06_adopt|

On-Time 10(90%)  Late: 1(9%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-11.0.22-ga| Tue Jan  9 21:19:49 UTC 2024 | Tue Jan  9 21:21:18 UTC 2024 |                 0 |
|       jdk-11.0.22+7_adopt| Tue Jan 16 22:07:11 UTC 2024 | Tue Jan 16 22:07:11 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  01-18-2024 |               2/1 |        Yes |       jdk-11.0.22+7_adopt|
|    aarch64|          mac |  01-18-2024 |               2/1 |        Yes |       jdk-11.0.22+7_adopt|
|        x64|      windows |  01-18-2024 |               2/1 |        Yes |       jdk-11.0.22+7_adopt|
|    aarch64|        linux |  01-19-2024 |               2/2 |        Yes |       jdk-11.0.22+7_adopt|
|        x64| alpine-linux |  01-19-2024 |               7/2 |        Yes |       jdk-11.0.22+7_adopt|
|        x32|      windows |  01-19-2024 |               7/2 |        Yes |       jdk-11.0.22+7_adopt|
|    ppc64le|        linux |  01-22-2024 |               7/5 |        Yes |       jdk-11.0.22+7_adopt|
|        arm|        linux |  01-23-2024 |               7/6 |        Yes |       jdk-11.0.22+7_adopt|
|        x64|          mac |  01-23-2024 |               2/6 |         No |       jdk-11.0.22+7_adopt|
|      s390x|        linux |  01-23-2024 |               7/6 |        Yes |       jdk-11.0.22+7_adopt|
|    aarch64|          mac |  01-22-2024 |               2/5 |        respin - No |       jdk-11.0.22+7_adopt|

On-Time 8(80%)  Late: 2(20%)


---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-17.0.10-ga| Tue Jan  9 21:18:15 UTC 2024 | Tue Jan  9 21:22:10 UTC 2024 |                 0 |
|       jdk-17.0.10+7_adopt| Tue Jan 16 22:42:11 UTC 2024 | Tue Jan 16 22:42:11 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|          mac |  01-17-2024 |               2/0 |        Yes |       jdk-17.0.10+7_adopt|
|    aarch64|          mac |  01-18-2024 |               2/1 |        Yes |       jdk-17.0.10+7_adopt|
|        x64|      windows |  01-18-2024 |               2/1 |        Yes |       jdk-17.0.10+7_adopt|
|        x64|        linux |  01-18-2024 |               2/1 |        Yes |       jdk-17.0.10+7_adopt|
|    aarch64|        linux |  01-18-2024 |               2/1 |        Yes |       jdk-17.0.10+7_adopt|
|        x64| alpine-linux |  01-19-2024 |               7/2 |        Yes |       jdk-17.0.10+7_adopt|
|    ppc64le|        linux |  01-19-2024 |               7/2 |        Yes |       jdk-17.0.10+7_adopt|
|        x32|      windows |  01-22-2024 |               7/5 |        Yes |       jdk-17.0.10+7_adopt|
|      s390x|        linux |  01-23-2024 |               7/6 |        Yes |       jdk-17.0.10+7_adopt|
|        arm|        linux |  01-23-2024 |               7/6 |        Yes |       jdk-17.0.10+7_adopt|

On-Time 10(100%)  Late: 0(0%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-21.0.2-ga| Tue Jan 16 16:19:00 UTC 2024 | Tue Jan 16 18:11:46 UTC 2024 |                 0 |
|       jdk-21.0.2+13_adopt| Tue Jan 16 23:09:10 UTC 2024 | Tue Jan 16 23:09:11 UTC 2024 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|          mac |  01-18-2024 |               2/1 |        Yes |       jdk-21.0.2+13_adopt|
|    aarch64|          mac |  01-18-2024 |               2/1 |        Yes |       jdk-21.0.2+13_adopt|
|        x64|        linux |  01-18-2024 |               2/1 |        Yes |       jdk-21.0.2+13_adopt|
|        x64|      windows |  01-20-2024 |               2/3 |         No |       jdk-21.0.2+13_adopt|
|    ppc64le|        linux |  01-22-2024 |               7/5 |        Yes |       jdk-21.0.2+13_adopt|
|      s390x|        linux |  01-22-2024 |               7/5 |        Yes |       jdk-21.0.2+13_adopt|
|      ppc64|          aix |  01-22-2024 |               7/5 |        Yes |       jdk-21.0.2+13_adopt|
|    aarch64|        linux |  01-23-2024 |               2/6 |         No |       jdk-21.0.2+13_adopt|
|    aarch64| alpine-linux |  01-24-2024 |               7/7 |        Yes |       jdk-21.0.2+13_adopt|
|        x64| alpine-linux |  01-24-2024 |               7/7 |        Yes |       jdk-21.0.2+13_adopt|

On-Time 8(80%)  Late: 2(20%)

</details>

<details><summary>October 2023</summary>

OCTLAv4 delays in getting TCK material for JDK21 (received October 9th, so completing September release during release prep week for October).

| Release activity | Score (% within target) | Days Over Target | Days Under Target | Notes|
| --- | --- | --- | --- | --- |
| jdk8u392  | On-Time 4(40%)  Late: 6(60%)  |  19 |  7 |  | 
| jdk-11.0.21  |  On-Time 7(70%)  Late: 3(30%)  | 7  | 17 |  |
| jdk-17.0.9 |  On-Time 7(64%)  Late: 4(36%) | 13  | 11 | Win64 and Win32 rebuilds required  |
| jdk-21.0.1  |  On-Time 3(38%)  Late: 5(62%) | 19  | 5 | Win64 rebuild required |

---
|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u392-ga| Sat Oct  7 21:09:58 UTC 2023 | Tue Oct 17 22:51:19 UTC 2023 |               -10 |
|        jdk8u392-b08_adopt| Tue Oct 17 23:14:11 UTC 2023 | Tue Oct 17 23:14:12 UTC 2023 |                 0 |

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|        linux |  10-19-2023 |               2/1 |        Yes |        jdk8u392-b08_adopt|
|        x64|      windows |  10-20-2023 |               2/2 |        Yes |        jdk8u392-b08_adopt|
|        x32|      windows |  10-20-2023 |               7/2 |        Yes |        jdk8u392-b08_adopt|
|        x64|        linux |  10-23-2023 |               2/5 |         No |        jdk8u392-b08_adopt|
|    ppc64le|        linux |  10-24-2023 |               7/6 |        Yes |        jdk8u392-b08_adopt|
|        x64|          mac |  10-25-2023 |               2/7 |         No |        jdk8u392-b08_adopt|
|        x64| alpine-linux |  10-26-2023 |               7/8 |         No |        jdk8u392-b08_adopt|
|        x64|      solaris |  10-27-2023 |               7/9 |         No |        jdk8u392-b08_adopt|
|    sparcv9|      solaris |  10-27-2023 |               7/9 |         No |        jdk8u392-b08_adopt|
|        arm|        linux |  10-31-2023 |              7/13 |         No | jdk8u392-b08-aarch32-20231020_adopt|

On-Time 4(40%)  Late: 6(60%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-11.0.21-ga| Fri Oct  6 05:33:33 UTC 2023 | Fri Oct  6 05:45:12 UTC 2023 |                 0 |
|       jdk-11.0.21+9_adopt| Tue Oct 17 21:07:15 UTC 2023 | Tue Oct 17 21:07:15 UTC 2023 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|          mac |  10-18-2023 |               2/0 |        Yes |       jdk-11.0.21+9_adopt|
|    aarch64|        linux |  10-18-2023 |               2/0 |        Yes |       jdk-11.0.21+9_adopt|
|        x64|      windows |  10-18-2023 |               2/0 |        Yes |       jdk-11.0.21+9_adopt|
|        x64|        linux |  10-18-2023 |               2/0 |        Yes |       jdk-11.0.21+9_adopt|
|        x64| alpine-linux |  10-19-2023 |               7/1 |        Yes |       jdk-11.0.21+9_adopt|
|    ppc64le|        linux |  10-23-2023 |               7/5 |        Yes |       jdk-11.0.21+9_adopt|
|    aarch64|          mac |  10-24-2023 |               2/6 |         No |       jdk-11.0.21+9_adopt|
|      s390x|        linux |  10-24-2023 |               7/6 |        Yes |       jdk-11.0.21+9_adopt|
|        arm|        linux |  10-26-2023 |               7/8 |         No |       jdk-11.0.21+9_adopt|
|        x32|      windows |  10-27-2023 |               7/9 |         No |       jdk-11.0.21+9_adopt|

On-Time 7(70%)  Late: 3(30%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-17.0.9-ga| Wed Oct 11 18:18:14 UTC 2023 | Wed Oct 11 18:19:06 UTC 2023 |                 0 |
|        jdk-17.0.9+9_adopt| Tue Oct 17 20:42:17 UTC 2023 | Tue Oct 17 20:42:18 UTC 2023 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|      windows |  10-27-2023 |               2/9 |         No |        jdk-17.0.9+9_adopt|
|        x32|      windows |  10-27-2023 |               7/9 |         No |        jdk-17.0.9+9_adopt|

On-Time 0(0%)  Late: 2(100%)

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-17.0.9-ga| Wed Oct 11 18:18:14 UTC 2023 | Wed Oct 11 18:19:06 UTC 2023 |                 0 |
|        jdk-17.0.9+9_adopt| Tue Oct 17 20:42:17 UTC 2023 | Tue Oct 17 20:42:18 UTC 2023 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64| alpine-linux |  10-19-2023 |               7/1 |        Yes |        jdk-17.0.9+9_adopt|
|        x64|        linux |  10-19-2023 |               2/1 |        Yes |        jdk-17.0.9+9_adopt|
|    aarch64|        linux |  10-19-2023 |               2/1 |        Yes |        jdk-17.0.9+9_adopt|
|    aarch64|          mac |  10-20-2023 |               2/2 |        Yes |        jdk-17.0.9+9_adopt|
|        x64|          mac |  10-23-2023 |               2/5 |         No |        jdk-17.0.9+9_adopt|
|    ppc64le|        linux |  10-23-2023 |               7/5 |        Yes |        jdk-17.0.9+9_adopt|
|        x32|      windows |  10-24-2023 |               7/6 |        Yes |        jdk-17.0.9+9_adopt|
|      s390x|        linux |  10-25-2023 |               7/7 |        Yes |        jdk-17.0.9+9_adopt|
|        arm|        linux |  10-26-2023 |               7/8 |         No |        jdk-17.0.9+9_adopt|

On-Time 7(77%)  Late: 2(22%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-21.0.1-ga| Thu Oct  5 13:08:46 UTC 2023 | Fri Oct 13 18:30:03 UTC 2023 |                -8 |
|       jdk-21.0.1+12_adopt| Wed Oct 18 17:09:15 UTC 2023 | Wed Oct 18 17:09:15 UTC 2023 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|      windows |  10-27-2023 |               2/9 |         No |       jdk-21.0.1+12_adopt|

On-Time 0(0%)  Late: 1(100%)

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-21.0.1-ga| Thu Oct  5 13:08:46 UTC 2023 | Fri Oct 13 18:30:03 UTC 2023 |                -8 |
|       jdk-21.0.1+12_adopt| Wed Oct 18 17:09:15 UTC 2023 | Wed Oct 18 17:09:15 UTC 2023 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|          mac |  10-24-2023 |               2/5 |         No |       jdk-21.0.1+12_adopt|
|        x64|        linux |  10-24-2023 |               2/5 |         No |       jdk-21.0.1+12_adopt|
|    aarch64|        linux |  10-24-2023 |               2/5 |         No |       jdk-21.0.1+12_adopt|
|        x64| alpine-linux |  10-24-2023 |               7/5 |        Yes |       jdk-21.0.1+12_adopt|
|    ppc64le|        linux |  10-24-2023 |               7/5 |        Yes |       jdk-21.0.1+12_adopt|
|    aarch64|          mac |  10-24-2023 |               2/5 |         No |       jdk-21.0.1+12_adopt|
|    aarch64| alpine-linux |  10-24-2023 |               7/6 |        Yes |       jdk-21.0.1+12_adopt|

On-Time 3(42%)  Late: 4(57%)
</details>

<details><summary>September 2023</summary>

Due to delays in getting TCK material (required legal work to gain access to OCTLAv4), we only received access to JDK21 material on October 9th.  Adding a column below, to account for that delay in terms of "elements outside of our control" towards achieving our release targets.

| Release activity | Score (% within target) | Days Over Target | Days Under Target | Notes|
| --- | --- | --- | --- | --- |
| jdk-21-ga  |  On-Time 6(86%) Late: 1(14%) **Adjusted** | 1  | 13 | TCK access received Oct 9th due to new OCTLAv4 agreement |

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|                 jdk-21-ga| Wed Aug  9 20:19:41 UTC 2023 | Tue Sep 19 19:41:37 UTC 2023 |               -40 |
|           jdk-21+35_adopt| Thu Aug 10 16:08:14 UTC 2023 | Thu Aug 10 16:08:14 UTC 2023 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time | Days to release adjusted 10-09-2023 TCK access |                     RTAG|
|        ---|          --- |         --- |               --- |        --- |     --- |               ---|
|        x64|        linux |  10-10-2023 |              2/22 |         No |      1   |  jdk-21+35_adopt|
|    aarch64|        linux |  10-10-2023 |              2/22 |         No |      1   |  jdk-21+35_adopt|
|        x64| alpine-linux |  10-10-2023 |              7/22 |         No |      1   |  jdk-21+35_adopt|
|        x64|          mac |  10-11-2023 |              2/23 |         No |      2   |  jdk-21+35_adopt|
|        x64|      windows |  10-11-2023 |              2/23 |         No |      2   |  jdk-21+35_adopt|
|    aarch64| alpine-linux |  10-11-2023 |              7/23 |         No |      2   |  jdk-21+35_adopt|
|    aarch64|          mac |  10-12-2023 |              2/24 |         No |      3   |  jdk-21+35_adopt|

On-Time 0(0%)  Late: 7(100%)
<br/>On-Time 6(86%) Late: 1(14%) Adjusted to TCK access 

</details>

<details><summary>July 2023</summary>

| Release activity | Score (% within target) | Days Over Target | Days Under Target | Notes|
| --- | --- | --- | --- | --- |
| jdk8u382  | On-Time 7(63%)  Late: 4(36%)  |  16 |  8 | arm_linux delays, only 1 viable machine is down | 
| jdk-11.0.20  |  On-Time 10(100%)  Late: 0(0%) | 0  | 19 | AIX parked due to upstream harfbuzz |
| jdk-17.0.8 |  On-Time 10(100%)  Late: 0(0%) | 0  | 23 | AIX parked due to upstream harfbuzz |
| jdk-20.0.2  |  On-Time 5(83%)  Late: 1(16%) | 1  | 6 |  |

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|               jdk8u382-ga| Fri Jul 14 06:13:25 UTC 2023 | Fri Jul 21 03:03:59 UTC 2023 |                -6 |
|        jdk8u382-b05_adopt| Wed Jul 19 15:30:06 UTC 2023 | Wed Jul 19 15:30:06 UTC 2023 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  07-21-2023 |               2/2 |        Yes |        jdk8u382-b05_adopt|
|    aarch64|        linux |  07-21-2023 |               2/2 |        Yes |        jdk8u382-b05_adopt|
|        x64|      windows |  07-21-2023 |               2/2 |        Yes |        jdk8u382-b05_adopt|
|        x64|          mac |  07-24-2023 |               2/4 |         No |        jdk8u382-b05_adopt|
|    ppc64le|        linux |  07-24-2023 |               7/4 |        Yes |        jdk8u382-b05_adopt|
|        x32|      windows |  07-25-2023 |               7/5 |        Yes |        jdk8u382-b05_adopt|
|        x64| alpine-linux |  07-25-2023 |               7/5 |        Yes |        jdk8u382-b05_adopt|
|        x64|      solaris |  07-26-2023 |               7/6 |        Yes |        jdk8u382-b05_adopt|
|    sparcv9|      solaris |  07-31-2023 |              7/11 |         No |        jdk8u382-b05_adopt|
|        arm|        linux |  08-01-2023 |              7/12 |         No | jdk8u382-b05-aarch32-20230719_adopt|
|      ppc64|          aix |  08-03-2023 |              7/14 |         No |        jdk8u382-b05_adopt|

On-Time 7(63%)  Late: 4(36%)

---


|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|            jdk-11.0.20-ga| Wed Jul  5 07:22:24 UTC 2023 | Wed Jul  5 07:23:34 UTC 2023 |                 0 |
|       jdk-11.0.20+8_adopt| Tue Jul 18 21:07:16 UTC 2023 | Tue Jul 18 21:07:17 UTC 2023 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|    aarch64|        linux |  07-20-2023 |               2/1 |        Yes |       jdk-11.0.20+8_adopt|
|        x64|        linux |  07-20-2023 |               2/1 |        Yes |       jdk-11.0.20+8_adopt|
|    ppc64le|        linux |  07-20-2023 |               7/1 |        Yes |       jdk-11.0.20+8_adopt|
|        x64|          mac |  07-20-2023 |               2/1 |        Yes |       jdk-11.0.20+8_adopt|
|        x64|      windows |  07-21-2023 |               2/2 |        Yes |       jdk-11.0.20+8_adopt|
|    aarch64|          mac |  07-21-2023 |               2/2 |        Yes |       jdk-11.0.20+8_adopt|
|        x64| alpine-linux |  07-21-2023 |               7/2 |        Yes |       jdk-11.0.20+8_adopt|
|        arm|        linux |  07-24-2023 |               7/5 |        Yes |       jdk-11.0.20+8_adopt|
|        x32|      windows |  07-24-2023 |               7/5 |        Yes |       jdk-11.0.20+8_adopt|
|      s390x|        linux |  07-25-2023 |               7/6 |        Yes |       jdk-11.0.20+8_adopt|

On-Time 10(100%)  Late: 0(0%)

---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-17.0.8-ga| Wed Jul  5 07:11:54 UTC 2023 | Wed Jul  5 07:14:17 UTC 2023 |                 0 |
|        jdk-17.0.8+7_adopt| Tue Jul 18 20:42:21 UTC 2023 | Tue Jul 18 20:42:21 UTC 2023 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|      windows |  07-20-2023 |               2/1 |        Yes |        jdk-17.0.8+7_adopt|
|        x64|          mac |  07-20-2023 |               2/1 |        Yes |        jdk-17.0.8+7_adopt|
|        x64|        linux |  07-20-2023 |               2/1 |        Yes |        jdk-17.0.8+7_adopt|
|    aarch64|          mac |  07-20-2023 |               2/1 |        Yes |        jdk-17.0.8+7_adopt|
|    ppc64le|        linux |  07-20-2023 |               7/1 |        Yes |        jdk-17.0.8+7_adopt|
|    aarch64|        linux |  07-20-2023 |               2/1 |        Yes |        jdk-17.0.8+7_adopt|
|        arm|        linux |  07-21-2023 |               7/2 |        Yes |        jdk-17.0.8+7_adopt|
|        x64| alpine-linux |  07-21-2023 |               7/2 |        Yes |        jdk-17.0.8+7_adopt|
|        x32|      windows |  07-25-2023 |               7/6 |        Yes |        jdk-17.0.8+7_adopt|
|      s390x|        linux |  07-25-2023 |               7/6 |        Yes |        jdk-17.0.8+7_adopt|

On-Time 10(100%)  Late: 0(0%)


---

|                       Tag|               Tagged Date |       Commit Date |              Days |
|                       ---|                       --- |               --- |               --- |
|             jdk-20.0.2-ga| Wed Jun 14 08:03:33 UTC 2023 | Mon Jul 17 05:53:31 UTC 2023 |               -32 |
|        jdk-20.0.2+9_adopt| Thu Jul 20 11:49:16 UTC 2023 | Thu Jul 20 11:49:16 UTC 2023 |                 0 |


|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|          mac |  07-21-2023 |               2/1 |        Yes |        jdk-20.0.2+9_adopt|
|    aarch64|          mac |  07-21-2023 |               2/1 |        Yes |        jdk-20.0.2+9_adopt|
|        x64|        linux |  07-21-2023 |               2/1 |        Yes |        jdk-20.0.2+9_adopt|
|    aarch64|        linux |  07-21-2023 |               2/1 |        Yes |        jdk-20.0.2+9_adopt|
|        x64|      windows |  07-24-2023 |               2/3 |         No |        jdk-20.0.2+9_adopt|
|        x64| alpine-linux |  07-25-2023 |               7/5 |        Yes |        jdk-20.0.2+9_adopt|

On-Time 5(83%)  Late: 1(16%)


</details>

<details><summary>April 2023</summary>


| Release activity | Score (% within target) | Days Over Target | Days Under Target |
| --- | --- | --- | --- |
| jdk8u372-b07  | On-Time 9(82%)  Late: 2(18%)  |  4 |  12 |
| jdk-11.0.19+7  |  On-Time 11(100%)  Late: 0(0%) | 0  | 21 |
| jdk-17.0.7+7  |  On-Time 11(100%)  Late: 0(0%) | 0  | 18 |
| jdk-20.0.1+9  |  On-Time 6(100%)  Late: 0(0%) | 0  | 4 |

Total Days over Target = 4
Total Days under Target = 55

---

Release tag: jdk8u372-b07_adopt on Tue Apr 18 23:14:10 UTC 2023

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  04-20-2023 |               2/1 |        Yes |        jdk8u372-b07_adopt|
|        x64|      windows |  04-20-2023 |               2/1 |        Yes |        jdk8u372-b07_adopt|
|    aarch64|        linux |  04-20-2023 |               2/1 |        Yes |        jdk8u372-b07_adopt|
|        x64|          mac |  04-20-2023 |               2/1 |        Yes |        jdk8u372-b07_adopt|
|    ppc64le|        linux |  04-25-2023 |               7/6 |        Yes |        jdk8u372-b07_adopt|
|        x64|      solaris |  04-25-2023 |               7/6 |        Yes |        jdk8u372-b07_adopt|
|        x32|      windows |  04-25-2023 |               7/6 |        Yes |        jdk8u372-b07_adopt|
|        x64| alpine-linux |  04-26-2023 |               7/7 |        Yes |        jdk8u372-b07_adopt|
|      ppc64|          aix |  04-27-2023 |               7/8 |         No |        jdk8u372-b07_adopt|
|        arm|        linux |  04-28-2023 |               7/2 |        Yes | jdk8u372-b07-aarch32-20230426_adopt|
|    sparcv9|      solaris |  04-29-2023 |              7/10 |         No |        jdk8u372-b07_adopt|

On-Time 9(82%)  Late: 2(18%)

---

Release tag: jdk-11.0.19+7_adopt on Tue Apr 18 22:07:10 UTC 2023

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  04-19-2023 |               2/0 |        Yes |       jdk-11.0.19+7_adopt|
|    aarch64|        linux |  04-19-2023 |               2/0 |        Yes |       jdk-11.0.19+7_adopt|
|        x64|      windows |  04-20-2023 |               2/1 |        Yes |       jdk-11.0.19+7_adopt|
|    aarch64|          mac |  04-20-2023 |               2/1 |        Yes |       jdk-11.0.19+7_adopt|
|        x64|          mac |  04-20-2023 |               2/1 |        Yes |       jdk-11.0.19+7_adopt|
|        arm|        linux |  04-21-2023 |               7/2 |        Yes |       jdk-11.0.19+7_adopt|
|    ppc64le|        linux |  04-21-2023 |               7/2 |        Yes |       jdk-11.0.19+7_adopt|
|        x64| alpine-linux |  04-25-2023 |               7/6 |        Yes |       jdk-11.0.19+7_adopt|
|      ppc64|          aix |  04-25-2023 |               7/6 |        Yes |       jdk-11.0.19+7_adopt|
|      s390x|        linux |  04-25-2023 |               7/6 |        Yes |       jdk-11.0.19+7_adopt|
|        x32|      windows |  04-25-2023 |               7/6 |        Yes |       jdk-11.0.19+7_adopt|

On-Time 11(100%)  Late: 0(0%) complete

---

Release tag: jdk-17.0.7+7_adopt on Tue Apr 18 21:42:14 UTC 2023

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  04-19-2023 |               2/0 |        Yes |        jdk-17.0.7+7_adopt|
|    aarch64|          mac |  04-19-2023 |               2/0 |        Yes |        jdk-17.0.7+7_adopt|
|    aarch64|        linux |  04-19-2023 |               2/0 |        Yes |        jdk-17.0.7+7_adopt|
|        x64|      windows |  04-20-2023 |               2/1 |        Yes |        jdk-17.0.7+7_adopt|
|        x64|          mac |  04-20-2023 |               2/1 |        Yes |        jdk-17.0.7+7_adopt|
|    ppc64le|        linux |  04-22-2023 |               7/3 |        Yes |        jdk-17.0.7+7_adopt|
|        arm|        linux |  04-24-2023 |               7/5 |        Yes |        jdk-17.0.7+7_adopt|
|      ppc64|          aix |  04-24-2023 |               7/5 |        Yes |        jdk-17.0.7+7_adopt|
|        x64| alpine-linux |  04-25-2023 |               7/6 |        Yes |        jdk-17.0.7+7_adopt|
|      s390x|        linux |  04-25-2023 |               7/6 |        Yes |        jdk-17.0.7+7_adopt|
|        x32|      windows |  04-26-2023 |               7/7 |        Yes |        jdk-17.0.7+7_adopt|

On-Time 11(100%)  Late: 0(0%)

---

Release tag: jdk-20.0.1+9_adopt on Wed Apr 19 12:11:13 UTC 2023 

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  04-20-2023 |               2/1 |        Yes |        jdk-20.0.1+9_adopt|
|    aarch64|        linux |  04-20-2023 |               2/1 |        Yes |        jdk-20.0.1+9_adopt|
|        x64|      windows |  04-21-2023 |               2/1 |        Yes |        jdk-20.0.1+9_adopt|
|    aarch64|          mac |  04-21-2023 |               2/2 |        Yes |        jdk-20.0.1+9_adopt|
|        x64|          mac |  04-21-2023 |               2/2 |        Yes |        jdk-20.0.1+9_adopt|
|        x64| alpine-linux |  04-25-2023 |               7/6 |        Yes |        jdk-20.0.1+9_adopt|

On-Time 6(100%)  Late: 0(0%) complete

</details>


<details><summary>March 2023</summary>

| Release activity | Score (% within target) | Days Over Target | Days Under Target |
| --- | --- | --- | --- |
| jdk-20+36  | On-Time 7(100%)  Late: 0(0%)  | 0  | 27 |

Release tag: jdk-20+36_adopt on Mon Feb 13 12:11:11 UTC 2023 
Calculated manually from the point in time when the TCK material is made available to the Temurin-Compliance project on Wed Mar 22 11:28:00 UTC 2023. 3 platforms were removed from the release matrix after determining that TCK could not be completed for those 3 platforms.
|   Platform|           OS |    Released | TCK material available | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |           ---|    --- |        --- |                       ---|
|    aarch64|        linux |  03-23-2023 |  03-22-2023        |    7/1 |         Yes |           jdk-20+36_adopt|
|        x64|          mac |  03-23-2023 |  03-22-2023        |    2/1 |         Yes |           jdk-20+36_adopt|
|        x64|        linux |  03-23-2023 |  03-22-2023        |    2/1 |         Yes |           jdk-20+36_adopt|
|        x64|      windows |  03-23-2023 |  03-22-2023        |    2/1 |         Yes |           jdk-20+36_adopt|
|    ppc64le|        linux |  03-23-2023 |  03-22-2023        |    7/1 |         Yes |           jdk-20+36_adopt|
|    aarch64|          mac |  03-23-2023 |  03-22-2023        |    7/1 |         Yes |           jdk-20+36_adopt|
|        x64| alpine-linux |  03-23-2023 |  03-22-2023        |    7/1 |         Yes |           jdk-20+36_adopt|
|      s390x|        linux |  Release cancelled |  03-22-2023               |    7/- |           N/A |           jdk-20+36_adopt|
|      ppc64|          aix |  Release cancelled |  03-22-2023               |    7/- |           N/A |           jdk-20+36_adopt|
|      arm32|        linux |  Release cancelled |  03-22-2023               |    7/- |           N/A |           jdk-20+36_adopt|

On-Time 7(100%)  Late: 0(0%)


</details>


<details>
<summary>January 2023</summary>

---

| Release activity | Score (% within target) | Days Over Target | Days Under Target |
| --- | --- | --- | --- |
| JDK8u362-b09  | On-Time 7(63%)  Late: 4(36%)  | 13 | 4|
| JDK11.0.18  |  On-Time 10(100%)  Late: 0(0%) | 0 | 20|
| JDK17.0.6  |  On-Time 10(90%)  Late: 1(9%) | 1 |22 |
| JDK19.0.2  |  On-Time 7(70%)  Late: 2(30%) | 5 | 3|

Total Days over Target = 13 
Total Days under Target = 49

---

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  01-20-2023 |               2/2 |        Yes |        jdk8u362-b09_adopt|
|        x64|          mac |  01-20-2023 |               2/2 |        Yes |        jdk8u362-b09_adopt|
|        x64|      windows |  01-23-2023 |               2/5 |         No |        jdk8u362-b09_adopt|
|        x32|      windows |  01-23-2023 |               7/5 |        Yes |        jdk8u362-b09_adopt|
|    aarch64|        linux |  01-24-2023 |               7/6 |        Yes |        jdk8u362-b09_adopt|
|    ppc64le|        linux |  01-24-2023 |               7/6 |        Yes |        jdk8u362-b09_adopt|
|        x64| alpine-linux |  01-25-2023 |               7/7 |        Yes |        jdk8u362-b09_adopt|
|        arm|        linux |  01-25-2023 |               7/7 |        Yes | jdk8u362-b09-aarch32-20230119_adopt|
|        x64|      solaris |  01-26-2023 |               7/8 |         No |        jdk8u362-b09_adopt|
|      ppc64|          aix |  01-27-2023 |               7/9 |         No |        jdk8u362-b09_adopt|
|    sparcv9|      solaris |  02-01-2023 |               7/14 |        No |        jdk8u362-b09_adopt|

On-Time 7(70%)  Late: 3(30%)

---

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|          mac |  01-19-2023 |               2/1 |        Yes |      jdk-11.0.18+10_adopt|
|        x64|        linux |  01-20-2023 |               2/1 |        Yes |      jdk-11.0.18+10_adopt|
|        arm|        linux |  01-20-2023 |               7/1 |        Yes |      jdk-11.0.18+10_adopt|
|        x64|      windows |  01-20-2023 |               2/2 |        Yes |      jdk-11.0.18+10_adopt|
|        x32|      windows |  01-21-2023 |               7/2 |        Yes |      jdk-11.0.18+10_adopt|
|        x64| alpine-linux |  01-23-2023 |               7/5 |        Yes |      jdk-11.0.18+10_adopt|
|    aarch64|        linux |  01-23-2023 |               7/5 |        Yes |      jdk-11.0.18+10_adopt|
|      s390x|        linux |  01-24-2023 |               7/5 |        Yes |      jdk-11.0.18+10_adopt|
|    ppc64le|        linux |  01-24-2023 |               7/6 |        Yes |      jdk-11.0.18+10_adopt|
|    aarch64|          mac |  01-25-2023 |               7/7 |        Yes |      jdk-11.0.18+10_adopt|

On-Time 10(100%)  Late: 0(0%)

---

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|        linux |  01-19-2023 |               2/1 |        Yes |       jdk-17.0.6+10_adopt|
|        arm|        linux |  01-20-2023 |               7/2 |        Yes |       jdk-17.0.6+10_adopt|
|        x64|      windows |  01-20-2023 |               2/2 |        Yes |       jdk-17.0.6+10_adopt|
|    aarch64|        linux |  01-20-2023 |               7/2 |        Yes |       jdk-17.0.6+10_adopt|
|        x64|          mac |  01-21-2023 |               2/3 |         No |       jdk-17.0.6+10_adopt|
|    ppc64le|        linux |  01-23-2023 |               7/5 |        Yes |       jdk-17.0.6+10_adopt|
|      ppc64|          aix |  01-23-2023 |               7/5 |        Yes |       jdk-17.0.6+10_adopt|
|        x64| alpine-linux |  01-23-2023 |               7/5 |        Yes |       jdk-17.0.6+10_adopt|
|    aarch64|          mac |  01-23-2023 |               7/5 |        Yes |       jdk-17.0.6+10_adopt|
|      s390x|        linux |  01-24-2023 |               7/5 |        Yes |       jdk-17.0.6+10_adopt|
|        x32|      windows |  01-24-2023 |               7/6 |        Yes |       jdk-17.0.6+10_adopt|

On-Time 10(90%)  Late: 1(9%)

---

|   Platform|           OS |    Released | Target/Actual(days) |    On-time |                      RTAG|
|        ---|          --- |         --- |               --- |        --- |                       ---|
|        x64|      windows |  01-20-2023 |               2/2 |        Yes |        jdk-19.0.2+7_adopt|
|        x64|        linux |  01-21-2023 |               2/3 |         No |        jdk-19.0.2+7_adopt|
|        x64|          mac |  01-23-2023 |               2/5 |         No |        jdk-19.0.2+7_adopt|
|        arm|        linux |  01-24-2023 |               7/6 |        Yes |        jdk-19.0.2+7_adopt|
|      s390x|        linux |  01-24-2023 |               7/6 |        Yes |        jdk-19.0.2+7_adopt|
|    ppc64le|        linux |  01-24-2023 |               7/6 |        Yes |        jdk-19.0.2+7_adopt|
|        x32|      windows |  01-25-2023 |               7/7 |        Yes |        jdk-19.0.2+7_adopt|
|    aarch64|        linux |  01-25-2023 |               7/7 |        Yes |        jdk-19.0.2+7_adopt|
|        x64| alpine-linux |  01-25-2023 |               7/7 |        Yes |        jdk-19.0.2+7_adopt|
|    aarch64|          mac |  01-26-2023 |               7/8 |         No |        jdk-19.0.2+7_adopt|

On-Time 7(70%)  Late: 3(30%)


</details>


<details>
<summary>October 2022</summary>

---

| Release activity | % within target | Days over Target | Days under Target |
| --- | --- | --- | --- |
| jdk8u352-b08 | 9% | 103| 0|
| jdk-11.0.17+8 | 27%| 52 | 2 |
| jdk-17.0.5+8 | 20%| 45 | 1 |
| jdk-19.0.1+10 | 0%| 60 |0 |

Total Days over Target = 260
Total Days under Target = 3

---

Release tag: jdk8u352-b08_adopt on Thu Oct 20 04:39:59 EDT 2022

|  Platform    |       OS  |  Released | Target/Actual(days)   | On-time            |          RTAG |
|  --- |  --- |  --- |  --- |  --- |  --- | 
|        x64   |      linux |  10-25-2022    |            2/5     |     No    |     jdk8u352-b08_adopt| 
|    ppc64le    |     linux |  10-27-2022       |         7/7      |   Yes     |    jdk8u352-b08_adopt| 
|    aarch64     |    linux |  10-28-2022   |             7/8     |     No    |     jdk8u352-b08_adopt| 
|        x64|  alpine-linux |  11-02-2022        |       7/13       |   No     |    jdk8u352-b08_adopt| 
  |      x64      |     mac |  11-03-2022  |             2/14   |       No  |       jdk8u352-b08_adopt| 
   |     arm    |     linux  | 11-03-2022         |      7/14    |      No|  jdk8u352-b08-aarch32-20221020_adopt| 
 |       x64 |      solaris|   11-04-2022      |         7/15  |        No       |  jdk8u352-b08_adopt| 
 |       x64   |    windows | 11-04-2022    |           2/15      |    No |        jdk8u352-b08_adopt| 
  |      x32   |    windows  | 11-04-2022   |            7/15       |   No    |     jdk8u352-b08_adopt| 
|      ppc64      |     aix |  11-10-2022   |            7/21  |        No   |      jdk8u352-b08_adopt| 
|    sparcv9  |     solaris |  11-15-2022    |           7/26  |        No    |     jdk8u352-b08_adopt| 

On-Time 1(9%)  Late: 10(90%)

---

Release tag: jdk-11.0.17+8_adopt on Tue Oct 18 17:07:11 EDT 2022

|  Platform    |       OS  |  Released | Target/Actual(days)   | On-time            |          RTAG |
|  --- |  --- |  --- |  --- |  --- |  --- | 
|        x64  |     windows |  10-25-2022       |         2/6    |      No    |    jdk-11.0.17+8_adopt | 
|        x64    |     linux |  10-25-2022    |            2/6   |       No |       jdk-11.0.17+8_adopt| 
  |      x64 | alpine-linux |  10-25-2022   |             7/6   |      Yes      |  jdk-11.0.17+8_adopt| 
|    aarch64    |     linux |  10-25-2022   |             7/6     |    Yes  |      jdk-11.0.17+8_adopt | 
|    ppc64le    |     linux  | 10-26-2022     |           7/7     |    Yes       | jdk-11.0.17+8_adopt| 
 |   aarch64   |        mac  | 10-27-2022        |        7/8     |     No   |     jdk-11.0.17+8_adopt| 
  |      x64    |       mac|   10-28-2022  |              2/9  |        No   |     jdk-11.0.17+8_adopt| 
|        x32  |     windows  | 11-01-2022      |         7/13   |       No    |    jdk-11.0.17+8_adopt| 
 |       arm  |       linux |  11-02-2022  |             7/14    |      No   |     jdk-11.0.17+8_adopt| 
  |    s390x     |    linux  | 11-04-2022      |         7/16  |        No |       jdk-11.0.17+8_adopt| 
  |    ppc64   |        aix |  11-09-2022 |              7/21       |   No     |   jdk-11.0.17+8_adopt| 

On-Time 3(27%)  Late: 8(72%)

---

Release tag: jdk-17.0.5+8_adopt on Tue Oct 18 16:42:12 EDT 2022

|  Platform    |       OS  |  Released | Target/Actual(days)   | On-time            |          RTAG |
|  --- |  --- |  --- |  --- |  --- |  --- | 
|        x64 | alpine-linux |  10-25-2022  |              7/6      |   Yes    |     jdk-17.0.5+8_adopt| 
|    aarch64   |      linux |  10-26-2022    |            7/7      |   Yes     |    jdk-17.0.5+8_adopt| 
 |       x64   |      linux |  10-26-2022 |               2/7    |      No     |    jdk-17.0.5+8_adopt| 
|        x64      |windows  | 10-26-2022     |           2/7     |     No    |     jdk-17.0.5+8_adopt| 
|    ppc64le   |      linux  | 10-28-2022  |              7/9  |        No     |    jdk-17.0.5+8_adopt| 
|        x64   |        mac |  10-28-2022  |              2/9      |    No  |       jdk-17.0.5+8_adopt| 
 |   aarch64       |    mac |  10-28-2022 |               7/9     |     No     |    jdk-17.0.5+8_adopt| 
 |       x32  |     windows |  11-01-2022     |          7/13      |    No  |       jdk-17.0.5+8_adopt| 
 |       arm     |    linux |  11-02-2022      |         7/14      |    No   |      jdk-17.0.5+8_adopt| 
   |   s390x    |     linux  | 11-06-2022       |        7/18     |     No |        jdk-17.0.5+8_adopt| 

On-Time 2(20%)  Late: 8(80%)

---

Release tag: jdk-19.0.1+10_adopt on Wed Oct 19 05:52:19 EDT 2022

|  Platform    |       OS  |  Released | Target/Actual(days)   | On-time            |          RTAG |
|  --- |  --- |  --- |  --- |  --- |  --- | 
 |        x64   |       linux  |  10-26-2022     |            2/6     |      No    |     jdk-19.0.1+10_adopt|  
|         x64 |  alpine-linux  |  10-27-2022    |             7/8      |     No    |     jdk-19.0.1+10_adopt|  
|     aarch64    |        mac|    10-28-2022    |             7/9       |    No   |      jdk-19.0.1+10_adopt|  
|     aarch64      |    linux  |  10-28-2022      |           7/9    |       No     |    jdk-19.0.1+10_adopt|  
  |       x64      |      mac|    10-31-2022   |             2/12   |        No |        jdk-19.0.1+10_adopt|  
  |       x64   |     windows  |  10-31-2022     |           2/12     |      No  |       jdk-19.0.1+10_adopt|  
  |       x32     |   windows |   11-02-2022   |             7/13    |       No   |      jdk-19.0.1+10_adopt|  
 |    ppc64le  |        linux  |  11-03-2022   |             7/15   |        No   |      jdk-19.0.1+10_adopt|  
  |       arm   |       linux  |  11-03-2022     |           7/15      |     No  |       jdk-19.0.1+10_adopt|  
 |      s390x      |    linux  |  11-04-2022     |           7/16  |         No     |    jdk-19.0.1+10_adopt|  

On-Time 0(0%)  Late: 10(100%)


</details>



<details>
<summary>July 2022</summary>

---

Manual versus auto tracking discrepancy lies with how the start time was measured, manual launch of pipeline versus when tag was actually available and also manual tracking takes weekends out of the calculation.

| Release activity | % within target (manual tracking) | % within target (automated tracking) | Days over target | Days under Target |
| --- | --- | --- | --- | --- |
| jdk8u345 respin | 63.6% | 36% |30 |13 |
|jdk11.0.16.1+1 respin | 90.9%| 54% | 12|15 |
|jdk17.0.4.1+1 respin | 72.7%| 70%| 12|7 |
|jdk-18.0.2.1+1 respin | 100%|70% |4 |25 |

Total Days over Target = 58
Total Days under Target = 60

---

| Tag | Available in repo | Pipeline launch Date | Delta |
| --- | --- | --- | --- |
| jdk8u345 |  Aug 1|  Aug 2 | 1 day delay| 
| jdk-11.0.16.1+1 | Aug 15|  Aug 18 | 3 day delay| 
| jdk-17.0.4.1+1 | Aug 17| Aug 18 | 1 day delay| 
| jdk-18.0.2.1+1 |  Aug 22| Aug 25|  3 day delay| 

If we automate the launching of the build pipelines, we will gain these delays back, which would mean we meet a lot more of our targets.

---

Release tag: jdk8u345-b01_adopt on Mon Aug  1 12:14:14 EDT 2022

|  Platform        |   OS   | Released |Target/Actual(days)   | On-time              |        RTAG |
| --- | --- | --- | --- | --- | --- |
  |      x64  |       linux  | 08-04-2022       |         2/3      |    No  |       jdk8u345-b01_adopt| 
|    aarch64  |       linux |  08-04-2022    |            7/3      |   Yes     |    jdk8u345-b01_adopt| 
|        x64 | alpine-linux |  08-04-2022     |           7/3     |    Yes     |    jdk8u345-b01_adopt| 
 |   ppc64le     |    linux  | 08-08-2022    |            7/6    |     Yes   |      jdk8u345-b01_adopt| 
|        x64     |      mac |  08-08-2022    |            2/6    |      No    |     jdk8u345-b01_adopt| 
|        x64    |   solaris  | 08-09-2022   |             7/8       |   No      |   jdk8u345-b01_adopt| 
|        arm     |    linux  | 08-10-2022 |               7/8       |   No|  jdk8u345-ga-aarch32-20220802_adopt| 
|        x64    |   windows |  08-04-2022   |             2/3    |      No      |   jdk8u345-b01_adopt| 
  |      x32      | windows  | 08-04-2022    |            7/3   |      Yes       |  jdk8u345-b01_adopt| 
 |     ppc64    |       aix |  08-19-2022   |            7/18    |      No   |      jdk8u345-b01_adopt| 
 |   sparcv9   |    solaris |  08-19-2022    |           7/18    |      No     |    jdk8u345-b01_adopt| 

On-Time 4(36%)  Late: 7(63%)

---

Release tag: jdk-11.0.16.1+1_adopt on Mon Aug 15 10:02:21 EDT 2022

|  Platform        |   OS   | Released |Target/Actual(days)   | On-time              |        RTAG |
| --- | --- | --- | --- | --- | --- |
 |       x64   |    windows|   08-19-2022    |            2/4      |    No   |   jdk-11.0.16.1+1_adopt| 
 |       x32  |     windows |  08-19-2022     |           7/4      |   Yes  |    jdk-11.0.16.1+1_adopt| 
|        arm     |    linux  | 08-19-2022   |             7/4    |     Yes  |    jdk-11.0.16.1+1_adopt| 
|        x64 | alpine-linux |  08-19-2022  |              7/4      |   Yes   |   jdk-11.0.16.1+1_adopt| 
|    aarch64     |    linux |  08-19-2022  |              7/4   |      Yes     | jdk-11.0.16.1+1_adopt| 
  |      x64     |    linux |  08-19-2022   |             2/4      |    No  |    jdk-11.0.16.1+1_adopt| 
|    aarch64     |      mac  | 08-19-2022         |       7/4    |     Yes   |   jdk-11.0.16.1+1_adopt| 
|      s390x    |     linux|   08-22-2022  |              7/7     |    Yes   |   jdk-11.0.16.1+1_adopt| 
|    ppc64le    |     linux  | 08-23-2022    |            7/8    |      No  |    jdk-11.0.16.1+1_adopt| 
 |       x64      |     mac  | 08-23-2022      |          2/8   |       No    |  jdk-11.0.16.1+1_adopt| 
 |     ppc64    |       aix  | 08-23-2022    |            7/8    |      No   |   jdk-11.0.16.1+1_adopt| 

On-Time 6(54%)  Late: 5(45%)

---

Release tag: jdk-17.0.4.1+1_adopt on Wed Aug 17 07:17:42 EDT 2022

|  Platform        |   OS   | Released |Target/Actual(days)   | On-time              |        RTAG |
| --- | --- | --- | --- | --- | --- |
  |    s390x    |     linux  | 08-23-2022  |              7/6       |  Yes   |    jdk-17.0.4.1+1_adopt| 
|    aarch64  |       linux  | 08-23-2022      |          7/6   |      Yes    |   jdk-17.0.4.1+1_adopt| 
 |       x64      |   linux  | 08-23-2022     |           2/6    |      No   |    jdk-17.0.4.1+1_adopt| 
 |   ppc64le    |     linux |  08-23-2022 |               7/6    |     Yes   |    jdk-17.0.4.1+1_adopt| 
  |      arm    |     linux  | 08-23-2022   |             7/6      |   Yes   |    jdk-17.0.4.1+1_adopt| 
  |      x64 | alpine-linux |  08-23-2022       |         7/6  |       Yes   |    jdk-17.0.4.1+1_adopt| 
 |   aarch64      |     mac |  08-23-2022    |            7/6      |   Yes    |   jdk-17.0.4.1+1_adopt | 
|    x64  |     windows |   08-23-2022 |               2/6 |         No    |   jdk-17.0.4.1+1_adopt| 
|        x32    |   windows |  08-23-2022    |            7/6        | Yes     |  jdk-17.0.4.1+1_adopt| 
|        x64    |       mac  | 08-23-2022        |        2/6        |  No    |   jdk-17.0.4.1+1_adopt| 

On-Time 7(70%)  Late: 3(30%)

---

Release tag: jdk-18.0.2.1+1_adopt on Mon Aug 22 15:11:14 EDT 2022

|  Platform        |   OS   | Released |Target/Actual(days)   | On-time              |        RTAG |
| --- | --- | --- | --- | --- | --- |
|        x64  |     windows |  08-26-2022   |             2/3    |      No   |    jdk-18.0.2.1+1_adopt| 
 |       x32    |   windows|   08-26-2022    |            7/3     |    Yes  |     jdk-18.0.2.1+1_adopt| 
|    aarch64    |       mac |  08-26-2022       |         7/3      |   Yes   |    jdk-18.0.2.1+1_adopt| 
|        x64      |     mac|   08-26-2022    |            2/3     |     No   |    jdk-18.0.2.1+1_adopt| 
|    aarch64   |      linux  | 08-26-2022|                7/3    |     Yes   |    jdk-18.0.2.1+1_adopt| 
|      s390x    |     linux  | 08-26-2022  |              7/3   |      Yes   |    jdk-18.0.2.1+1_adopt| 
 |       x64    |     linux|   08-26-2022    |            2/4        |  No      | jdk-18.0.2.1+1_adopt| 
 |       arm    |     linux |  08-26-2022      |          7/4    |     Yes    |   jdk-18.0.2.1+1_adopt| 
|    ppc64le     |    linux |  08-27-2022   |             7/4       |  Yes    |   jdk-18.0.2.1+1_adopt| 
|        x64 | alpine-linux |  08-27-2022       |         7/4      |   Yes   |    jdk-18.0.2.1+1_adopt| 

On-Time 7(70%)  Late: 3(30%)

</details>


<details>
<summary>April 2022</summary>

---

| Release activity | % within target (auto tracking) | Days over Target | Days under Target |
| --- | --- | --- | --- |
| jdk8u332-b09 | 0% | 95 | 0|
| jdk-11.0.15+10 | 54%|48 | 4|
| jdk-17.0.3+7 | 70%| 23| 9|
| jdk-18.0.1+10 | 10%|63 | 0|

Total Days over Target: 229
Total Days under Target: 13

---

Release tag: jdk8u332-b09_adopt on Wed Apr 20 10:14:25 EDT 2022

|  Platform    |       OS  |  Released | Target/Actual(days)   | On-time            |          RTAG |
|  --- |  --- |  --- |  --- |  --- |  --- | 
|         x64  |        linux  |  04-27-2022      |           2/7    |       No  |        jdk8u332-b09_adopt|  
|     aarch64  |        linux  |  04-28-2022  |               7/8      |     No       |   jdk8u332-b09_adopt|  
|         x64      |      mac |   05-02-2022   |             2/12     |      No     |     jdk8u332-b09_adopt|  
|      x64      |  solaris  |  05-03-2022  |              7/13    |       No       |   jdk8u332-b09_adopt|  
|         x64 |  alpine-linux |   05-04-2022         |       7/13    |       No      |    jdk8u332-b09_adopt|  
|     ppc64le   |       linux |   05-04-2022     |           7/14      |     No     |     jdk8u332-b09_adopt|  
|         arm   |       linux|    05-04-2022 |               7/14       |    No |  jdk8u332-b09-aarch32-20220420_adopt|  
|       x64   |     windows |   05-05-2022    |            2/14   |        No   |       jdk8u332-b09_adopt|  
|         x32 |       windows |   05-05-2022  |              7/14   |        No    |      jdk8u332-b09_adopt|  
|       ppc64    |        aix  |  05-13-2022      |          7/22      |     No   |       jdk8u332-b09_adopt|  
 |    sparcv9    |    solaris  |  05-17-2022       |         7/26      |     No      |    jdk8u332-b09_adopt|  

On-Time 0(0%)  Late: 11(100%)

---

Release tag: jdk-11.0.15+10_adopt on Tue Apr 19 15:58:30 EDT 2022

|  Platform    |       OS  |  Released | Target/Actual(days)   | On-time            |          RTAG |
|  --- |  --- |  --- |  --- |  --- |  --- | 
|         x64     |     linux |   04-22-2022       |          2/2      |    Yes    |    jdk-11.0.15+10_adopt|  
|         x64     |   windows  |  04-25-2022   |              2/5    |       No   |     jdk-11.0.15+10_adopt|  
|         x64   |         mac |   04-26-2022  |               2/6     |      No     |   jdk-11.0.15+10_adopt|  
|     aarch64   |       linux  |  04-26-2022    |             7/6   |       Yes   |     jdk-11.0.15+10_adopt|  
|       s390x      |    linux  04-26-2022     |            7/6       |   Yes  |      jdk-11.0.15+10_adopt|  
|         x64 |  alpine-linux  |  04-26-2022 |                7/6    |      Yes   |     jdk-11.0.15+10_adopt|  
 |    ppc64le     |     linux |   04-26-2022     |            7/6     |     Yes     |   jdk-11.0.15+10_adopt|  
  |       arm      |    linux  |  04-27-2022       |          7/7    |      Yes   |     jdk-11.0.15+10_adopt|  
  |       x32      |  windows |   05-06-2022     |           7/16      |     No     |   jdk-11.0.15+10_adopt|  
  |     ppc64      |      aix  |  05-13-2022 |               7/23     |      No      |  jdk-11.0.15+10_adopt|  
 |    aarch64      |      mac|    05-13-2022        |        7/23     |      No  |      jdk-11.0.15+10_adopt|  

On-Time 6(54%)  Late: 5(45%)

---

Release tag: jdk-17.0.3+7_adopt on Tue Apr 19 16:42:28 EDT 2022

|  Platform    |       OS  |  Released | Target/Actual(days)   | On-time            |          RTAG |
|  --- |  --- |  --- |  --- |  --- |  --- | 
   |      x64     |     linux |   04-21-2022    |             2/1       |   Yes       |   jdk-17.0.3+7_adopt | 
|     x64   |         mac   | 04-22-2022       |          2/2    |      Yes       |   jdk-17.0.3+7_adopt | 
|    x64    |    windows  |  04-25-2022     |            2/5   |        No   |       jdk-17.0.3+7_adopt | 
 |    aarch64     |     linux   | 04-25-2022  |               7/5     |     Yes   |       jdk-17.0.3+7_adopt | 
 |    ppc64le    |      linux   | 04-25-2022        |         7/5       |   Yes      |    jdk-17.0.3+7_adopt | 
|       arm   |       linux   | 04-25-2022       |          7/5    |      Yes    |      jdk-17.0.3+7_adopt | 
|     s390x        |  linux  |  04-25-2022       |          7/5      |    Yes     |     jdk-17.0.3+7_adopt | 
|       x64  | alpine-linux   | 04-27-2022     |            7/7      |    Yes    |      jdk-17.0.3+7_adopt | 
|     x32       | windows   | 05-04-2022     |           7/14     |      No     |     jdk-17.0.3+7_adopt | 
 |    aarch64       |     mac   | 05-10-2022   |             7/20    |       No    |      jdk-17.0.3+7_adopt | 

On-Time 7(70%)  Late: 3(30%)

---

Release tag: jdk-18.0.1+10_adopt on Wed Apr 20 04:18:03 EDT 2022

|  Platform    |       OS  |  Released | Target/Actual(days)   | On-time            |          RTAG |
|  --- |  --- |  --- |  --- |  --- |  --- | 
|  x64     |     linux  |  04-22-2022          |       2/2     |     Yes    |     jdk-18.0.1+10_adopt|  
|   x64  |      windows |   04-27-2022    |             2/7      |     No    |     jdk-18.0.1+10_adopt|  
|   x64       |     mac  |  04-28-2022     |            2/8      |     No     |    jdk-18.0.1+10_adopt|  
|  aarch64    |      linux  |  05-02-2022      |          7/12     |      No   |      jdk-18.0.1+10_adopt|  
|  ppc64le      |    linux  |  05-02-2022    |            7/12      |     No     |    jdk-18.0.1+10_adopt|  
|  x64 |  alpine-linux |   05-03-2022  |              7/13     |      No      |   jdk-18.0.1+10_adopt|  
|  s390x     |     linux  |  05-03-2022    |            7/13      |     No   |      jdk-18.0.1+10_adopt|  
|  arm     |     linux |   05-04-2022    |            7/14     |      No   |      jdk-18.0.1+10_adopt|  
|  x32   |     windows  |  05-04-2022     |           7/14       |    No     |    jdk-18.0.1+10_adopt|  
|  aarch64   |         mac |   05-13-2022      |          7/23      |     No   |      jdk-18.0.1+10_adopt|  

On-Time 1(10%)  Late: 9(90%)

</details>


<details>
<summary>January 2022</summary>

---

| Release activity | % within target | Days over Target | Days under Target |
| --- | --- | --- | --- |
| jdk8u322-b06 | 0% | 99 | 0|
| jdk-11.0.14.1+1 respin |  90%| 20| 30|
|  jdk-11.0.14+9|  40%|8 | 8|
|  jdk-17.0.2+8|10%|62 |0 |

Total Days over Target (exclude jdk-11.0.14+9) : 181
Total Days under Target (exclude jdk-11.0.14+9) : 30

---

Release tag: jdk8u322-b06_adopt on Wed Jan 19 00:14:34 EST 2022

|  Platform        |   OS   | Released |Target/Actual(days)   | On-time              |        RTAG |
| --- | --- | --- | --- | --- | --- |
 |       x64   |        mac |  01-25-2022    |            2/6    |      No   |      jdk8u322-b06_adopt| 
|        x64    |   windows |  01-25-2022    |            2/6     |     No   |      jdk8u322-b06_adopt| 
 |       x64     |    linux |  01-25-2022   |             2/6     |     No  |       jdk8u322-b06_adopt| 
|    aarch64       |  linux  | 01-27-2022       |         7/8    |      No   |      jdk8u322-b06_adopt| 
|      ppc64 |          aix  | 01-27-2022      |          7/8   |       No       |  jdk8u322-b06_adopt| 
|    ppc64le     |    linux  | 01-27-2022  |              7/8      |    No      |   jdk8u322-b06_adopt| 
|    sparcv9    |   solaris  | 02-03-2022    |           7/15     |     No      |   jdk8u322-b06_adopt| 
|        x64  |     solaris  | 02-03-2022|               7/15    |      No |        jdk8u322-b06_adopt| 
|        x32   |    windows |  02-07-2022   |            7/19  |        No    |     jdk8u322-b06_adopt| 
|        arm     |    linux  | 02-10-2022     |          7/22     |     No | jdk8u322-b06-aarch32-20220124_adopt| 
| x64 | alpine-linux  | 03-08-2022      |         7/48       |   No    |     jdk8u322-b06_adopt| 

On-Time 0(0%)  Late: 11(100%)

---

Release tag: jdk-11.0.14.1+1_adopt on Mon Feb  7 12:07:41 EST 2022 (Respin?)

|  Platform        |   OS   | Released |Target/Actual(days)   | On-time              |        RTAG |
| --- | --- | --- | --- | --- | --- |
|        x64     |      mac|   02-10-2022          |      2/2      |   Yes  |    jdk-11.0.14.1+1_adopt| 
|        x64     |  windows  | 02-10-2022   |             2/2    |     Yes  |    jdk-11.0.14.1+1_adopt| 
|        x32    |   windows |  02-10-2022   |             7/2     |    Yes   |   jdk-11.0.14.1+1_adopt| 
|    aarch64    |     linux |  02-10-2022    |            7/2   |      Yes  |    jdk-11.0.14.1+1_adopt| 
|        arm   |      linux  | 02-10-2022   |             7/2  |       Yes  |    jdk-11.0.14.1+1_adopt| 
|      ppc64      |     aix  | 02-10-2022    |            7/2      |   Yes|      jdk-11.0.14.1+1_adopt| 
|    ppc64le     |    linux  | 02-10-2022   |             7/2   |      Yes  |    jdk-11.0.14.1+1_adopt| 
|      s390x  |       linux  | 02-10-2022   |             7/2  |       Yes |     jdk-11.0.14.1+1_adopt| 
|        x64    |     linux  | 02-10-2022       |         2/2       |  Yes   |   jdk-11.0.14.1+1_adopt| 
|        x64 | alpine-linux |  03-07-2022     |          7/27     |     No  |    jdk-11.0.14.1+1_adopt| 

On-Time 9(90%)  Late: 1(10%)

Release tag: jdk-11.0.14+9_adopt on Tue Jan 18 16:51:52 EST 2022 

|  Platform        |   OS   | Released |Target/Actual(days)   | On-time              |        RTAG |
| --- | --- | --- | --- | --- | --- | 
|   aarch64    |     linux  | 01-21-2022       |         7/3   |      Yes  |      jdk-11.0.14+9_adopt| 
|      ppc64  |         aix  | 01-21-2022        |        7/3   |      Yes      |  jdk-11.0.14+9_adopt| 
|        x64    |     linux  | 01-21-2022   |             2/3      |    No    |    jdk-11.0.14+9_adopt| 
|        x64     |      mac |  01-21-2022      |          2/3      |    No  |      jdk-11.0.14+9_adopt| 
|        x64   |    windows  | 01-21-2022      |          2/3     |     No    |    jdk-11.0.14+9_adopt| 
|    ppc64le     |    linux |  01-26-2022     |           7/7  |       Yes   |     jdk-11.0.14+9_adopt| 
|        x64 | alpine-linux  | 01-26-2022  |              7/7      |   Yes    |   jdk-11.0.14+9_adopt| 
|      s390x    |     linux  | 01-27-2022    |            7/8       |   No     |   jdk-11.0.14+9_adopt| 
|        arm     |    linux  | 01-28-2022   |             7/9       |   No     |   jdk-11.0.14+9_adopt| 
|        x32    |   windows |  01-28-2022   |             7/9      |    No   |     jdk-11.0.14+9_adopt| 

On-Time 4(40%)  Late: 6(60%)

---

Release tag: jdk-17.0.2+8_adopt on Thu Jan 20 05:35:44 EST 2022

|  Platform        |   OS   | Released |Target/Actual(days)   | On-time              |        RTAG |
| --- | --- | --- | --- | --- | --- | 
|    aarch64 |          mac |  01-27-2022     |           7/7    |     Yes    |     jdk-17.0.2+8_adopt| 
|        x64      |     mac  | 01-27-2022  |              2/7     |     No    |     jdk-17.0.2+8_adopt| 
|        x64    |   windows  | 01-27-2022  |              2/7    |      No      |   jdk-17.0.2+8_adopt| 
|    aarch64    |     linux |  01-28-2022      |          7/8     |     No     |    jdk-17.0.2+8_adopt| 
|        x64 | alpine-linux  | 01-28-2022       |         7/8    |      No     |    jdk-17.0.2+8_adopt| 
|        x64   |      linux |  01-28-2022           |     2/8 |         No     |    jdk-17.0.2+8_adopt| 
|    ppc64le     |    linux  | 01-31-2022       |        7/11      |    No   |      jdk-17.0.2+8_adopt| 
|        arm     |    linux  | 02-01-2022         |      7/12   |       No |        jdk-17.0.2+8_adopt| 
|      s390x    |     linux  | 02-01-2022       |        7/12   |       No     |    jdk-17.0.2+8_adopt| 
|        x32      | windows  | 02-26-2022      |         7/37       |   No    |     jdk-17.0.2+8_adopt| 

On-Time 1(10%)  Late: 9(90%)

</details>

