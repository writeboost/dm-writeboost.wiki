## Math

To explain the principle of log-structured caching, the best way is to use little maths.

The current state of the storage is given by the following equation. The **InitState** is the initial state of the backing store when you started the writeboost'd device. It's an accumulation of side-effects of logs from the beginning to the present (**CID** means Current ID).

<img src="http://www.sciweavers.org/tex2img.php?eq=CurrentState%20%3D%20InitState%20%2B%20%5Csum_%7Bk%3D1%7D%5E%7BCID%7D%20%7BLog%7D_k&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt="CurrentState = InitState + \sum_{k=1}^{CID} {Log}_k" width="307" height="53" />

The second term of the rhs can be decomposed into three terms and the equation becomes

<img src="http://www.sciweavers.org/tex2img.php?eq=InitState%20%2B%20%5Csum_%7Bk%3D1%7D%5E%7BLWID%7D%20%7BLog%7D_k%20%2B%20%20%5Csum_%7Bk%3DLWID%2B1%7D%5E%7BLFID%7D%20%7BLog%7D_k%20%2B%20RambufState&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt="InitState + \sum_{k=1}^{LWID} {Log}_k +  \sum_{k=LWID+1}^{LFID} {Log}_k + RambufState" width="447" height="53" />

where **LWID** means Last Writeback ID and **LFID** means Last Flushed ID. And the **Rambuf** is side-effects that is still in volatile rambuf but not flushed to the caching device yet. Writeboost is designed to follow this equation by writing back the logs from the older one and never write back any newer side-effects before older logs is finished written back.

Now let's think about the situation that we've accidentally lost the caching device. This is a situation which should be carefully considered when it comes to production use. Losing caching device means losing side-effects after LWID so the CurrentState becomes

<img src="http://www.sciweavers.org/tex2img.php?eq=InitState%20%2B%20%5Csum_%7Bk%3D1%7D%5E%7BLWID%7D%20%7BLog%7D_k&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt="InitState + \sum_{k=1}^{LWID} {Log}_k" width="176" height="53" />

The point is, the CurrentState left is some kind of snapshot of older time when the CID was the LWID. Therefore, the filesystem or database using the writeboost'd device doesn't corrupt (precisely, it may corrupt due to the log boundary) but forgot some newer memories.

This property is quite helpful in the production use case and may let you reduce the extra costs to protect the caching device by using RAID, depending on the use case.

