# How to report a bug

You are using dm-writeboost and you met a kernel panic. Take a breath first.

I am really a busy person so I will ignore non-scientific
issue reporting such as ones that only copy-and-paste dmseg and yelling "This is a bug! You are stupid! You are a loser!". No time to deal with these kind of person.

To investigate the true cause of your problem, the problem is likely outside
dm-writeboost or just because you didn't read docs carefully, I need enough information.
Our discussion should be always based on evidence, not intuition.

So please share these information:

* [1] What did you do? What workload? How the system is configured?
* [1] Is it reproducible? How long does it take to reproduce?
* [1] Why do we need to fix it? And the reason.
* [1] What do you think the cause is? And the reason.
* [1] dmesg
* [2] `uname -a` or [1] `uname -r`
* [2] /proc/diskstats
* [2] lsblk
* [1] `dmsetup targets`
* [1] `dmsetup table wb`
* [1] `dmsetup status wb`

where  
[1] -> Must  
[2] -> If it contains information that can't be public it's ok to share partially in Github issue but send me the all information you got by e-mail.