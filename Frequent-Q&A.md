This is list of very frequent questions and the answers to them.

**Q. I recreate the writeboost'd device the second time and it's too slow**  
**A.** Writeboost is log-structured caching. Since it's log-structured, it requires "log-replay" at the startup to reconstruct the in-memory metadata from the logs and also validate the logs (each has checksum). The spending time of log-replay is mostly proportional to the size of the caching device. It may take hours in case the caching device is huge but I have no priority to optimize the log-replay algorithm. This may first sound disappointing to you but since storage server maintenance is really occasional and maintenance typically includes other tasks, taking hours to restart isn't much to care. Since the awesome performance and the safety of writeboost is given by the log-structured nature, the shortcoming is negligible.

**Q. Can't create a writeboost'd device**  
**A.** This is typically because you forgot to have the first sector of **caching device** zeroed out before first constructing the writeboost'd device. By zeroing out the sector, writeboost reformats the caching device in initialization. Note don't do this when you rebuild the writeboost'd device otherwise the cached data are all gone.

**Q. Why optional parameters are set zero by default?**  
**A.**

**Q. How much memory do we need to construct a writeboost'd device?**  
**A.**

**Q. Why is read-caching is marked experimental?**  
**A.**

**Q. drop_caches never ends**  
**A.**

**Q. What is "update_sb_record_interval"?**  
**A.**