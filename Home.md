# TTM snippet:

Ok let us recap what TTMs TT shrinker does here:

1. We got memory which is not swapable because it might be accessed by the GPU at any time.
2. Make sure the memory is not accessed by the GPU and driver need to grab a lock before they can make it accessible again.
3. Allocate a shmem file and copy over the not swapable pages.
4. Free the not swapable/reclaimable pages.

The pages we got from the shmem file are easily swapable to disk after the copy is completed. But only if IO is not already blocked because the shrinker was called from an allocation restricted by GFP_NOFS or GFP_NOIO.

https://www.spinics.net/lists/dri-devel/msg292055.html