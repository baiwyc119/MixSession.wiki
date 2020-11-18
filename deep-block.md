#### Start
symbol break: [XXHttpHelper httpSearchTitleWithSearchKey:pageNo:successHandler:failureHandler:]
### DEBUG
1. (lldb) p $arg1
   * (unsigned long) $0 = 10769307216
2. (lldb) p $arg2
   * (unsigned long) $1 = 4393405655
3. (lldb) p $arg3
   * (unsigned long) $2 = 10798297712
4. (lldb) p $arg4
   * (unsigned long) $3 = 0
5. (lldb) p $arg5
   * (unsigned long) $4 = 6090045384
6. (lldb) p $arg6
   * (unsigned long) $5 = 6090045344
7. (lldb) register read
   * General Purpose Registers:
        x0 = 0x0000000281e69650
        x1 = 0x0000000105de0cd7  "httpSearchTitleWithSearchKey:pageNo:successHandler:failureHandler:"
        x2 = 0x0000000283a0f270
        x3 = 0x0000000000000000
        x4 = 0x000000016afeb7c8
        x5 = 0x000000016afeb7a0
        x6 = 0x00000001b7eef084  Foundation`NSKeyValuePushPendingNotificationPerThread
        x7 = 0x000000016afeb760
        x8 = 0x000000016afeb7a0
        x9 = 0x0000000000000000
       x10 = 0x0000000000000017
       x11 = 0x000000013940aac8
       x12 = 0x0000000000000014
       x13 = 0x0000000000000000
       x14 = 0x0000000105de0751  "httpGetThemeDiscussOfUserWithThemeID:userID:pageID:successHandler:failureHandler:"
       x15 = 0x0000000106047258  (void *)0x0000000105de0751
       x16 = 0x0000002500000018
       x17 = 0x0000000105176720  xxx`-[XXHttpHelper httpSearchTitleWithSearchKey:pageNo:successHandler:failureHandler:]
       x18 = 0x0000000000000000
       x19 = 0x0000000137d39a10
       x20 = 0x000000013960fb30
       x21 = 0x00000002054b2000  _MergedGlobals.9 + 16
       x22 = 0x00000001f384bcf2  
       x23 = 0x0000000000000000
       x24 = 0x0000000205498000  UIKitCore`_MergedGlobals + 36
       x25 = 0x00000001f399f000  
       x26 = 0x0000000139407820
       x27 = 0x000000013960fb30
       x28 = 0x0000000000000000``
        fp = 0x000000016afeb800
        lr = 0x0000000104f64948  xxx`-[SearchTopicControllerViewController requestData] + 476
        sp = 0x000000016afeb740
        pc = 0x0000000105176720  xxx`-[XXHttpHelper httpSearchTitleWithSearchKey:pageNo:successHandler:failureHandler:]
      cpsr = 0x40000000
### BLOCK
   block is kind of NSObject, NSBlock; three kind: nsmallocblock, nsglobalblock,nsstackblock
`struct Block_literal_1 {
    void *isa; // initialized to &_NSConcreteStackBlock or &_NSConcreteGlobalBlock
    int flags;
    int reserved;
    R (*invoke)(struct Block_literal_1 *, P...);
    struct Block_descriptor_1 {
    unsigned long int reserved;         // NULL
        unsigned long int size;         // sizeof(struct Block_literal_1)
        // optional helper functions
        void (*copy_helper)(void *dst, void *src);     // IFF (1<<25)
        void (*dispose_helper)(void *src);             // IFF (1<<25)
        // required ABI.2010.3.16
        const char *signature;                         // IFF (1<<30)
    } *descriptor;
    // imported variables
};`

### Docs
* http://flyoceanfish.top/2018/04/28/iOS%E4%B8%ADBlocks%E8%AF%A6%E8%A7%A3/
* http://clang.llvm.org/docs/Block-ABI-Apple.html
* https://nshipster.cn/type-encodings/
