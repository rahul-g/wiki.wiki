* thread #9: tid = 0x6d29, 0x0000000116e90876 Chromium Framework`content::CompositorOutputSurface::SwapBuffers(this=0x00007f9cb3e23b10, frame=0x0000000138c68378) + 1318 at compositor_output_surface.cc:159, name = 'Compositor', stop reason = breakpoint 3.1
  * frame #0: 0x0000000116e90876 Chromium Framework`content::CompositorOutputSurface::SwapBuffers(this=0x00007f9cb3e23b10, frame=0x0000000138c68378) + 1318 at compositor_output_surface.cc:159
    frame #1: 0x000000010ec9d820 Chromium Framework`cc::DelegatingRenderer::SwapBuffers(this=0x00007f9cb3c1cdb0, metadata=0x0000000138c684d0) + 432 at delegating_renderer.cc:105
    frame #2: 0x000000010eeccfb0 Chromium Framework`cc::LayerTreeHostImpl::SwapBuffers(this=0x00007f9cb502e000, frame=0x0000000138c686a8) + 656 at layer_tree_host_impl.cc:1631
    frame #3: 0x000000010ef3a38e Chromium Framework`cc::ThreadProxy::DrawSwapInternal(this=0x00007f9cb3e1f270, forced_draw=false) + 1326 at thread_proxy.cc:1027
    frame #4: 0x000000010ef3ab7a Chromium Framework`cc::ThreadProxy::ScheduledActionDrawAndSwapIfPossible(this=0x00007f9cb3e1f270) + 538 at thread_proxy.cc:1059
    frame #5: 0x000000010ef3abec Chromium Framework`non-virtual thunk to cc::ThreadProxy::ScheduledActionDrawAndSwapIfPossible(this=0x00007f9cb3e1f2a0) + 44 at thread_proxy.cc:1060
    frame #6: 0x000000010ee5bc1f Chromium Framework`cc::Scheduler::DrawAndSwapIfPossible(this=0x00007f9cb3e20130) + 47 at scheduler.cc:662
    frame #7: 0x000000010ee58458 Chromium Framework`cc::Scheduler::ProcessScheduledActions(this=0x00007f9cb3e20130) + 984 at scheduler.cc:703
    frame #8: 0x000000010ee570c2 Chromium Framework`cc::Scheduler::OnBeginImplFrameDeadline(this=0x00007f9cb3e20130) + 290 at scheduler.cc:640
    frame #9: 0x000000010ee609ee Chromium Framework`base::internal::RunnableAdapter<void (this=0x0000000138c692f8, object=0x00007f9cb3e20130)()>::Run(cc::Scheduler*) + 126 at bind_internal.h:185
    frame #10: 0x000000010ee60891 Chromium Framework`base::internal::InvokeHelper<true, void, base::internal::RunnableAdapter<void (runnable=(method_ = 0x000000010ee56fa0), weak_ptr=0x00007f9cb3e207b0)()>, void (base::WeakPtr<cc::Scheduler> const&)>::MakeItSo(base::internal::RunnableAdapter<void (cc::Scheduler::*)()>, base::WeakPtr<cc::Scheduler> const&) + 81 at bind_internal.h:391
    frame #11: 0x000000010ee607d5 Chromium Framework`base::internal::Invoker<1, base::internal::BindState<base::internal::RunnableAdapter<void (base=0x00007f9cb3e20790)()>, void (cc::Scheduler*), void (base::WeakPtr<cc::Scheduler>)>, void (cc::Scheduler*)>::Run(base::internal::BindStateBase*) + 101 at bind_internal.h:475
    frame #12: 0x000000011352848f Chromium Framework`base::Callback<void (this=0x00007f9cb3e20308)>::Run() const + 63 at callback.h:396
    frame #13: 0x000000010ee97fbc Chromium Framework`base::CancelableCallback<void (this=0x00007f9cb3e202e8)>::Forward() const + 44 at cancelable_callback.h:106
    frame #14: 0x000000010ee986ee Chromium Framework`base::internal::RunnableAdapter<void (this=0x0000000138c693f8, object=0x00007f9cb3e202e8)>::*)() const>::Run(base::CancelableCallback<void ()> const*) + 126 at bind_internal.h:205
    frame #15: 0x000000010ee98591 Chromium Framework`base::internal::InvokeHelper<true, void, base::internal::RunnableAdapter<void (runnable=(method_ = 0x000000010ee97f90), weak_ptr=0x00007f9cb3e19b10)>::*)() const>, void (base::WeakPtr<base::CancelableCallback<void ()> > const&)>::MakeItSo(base::internal::RunnableAdapter<void (base::CancelableCallback<void ()>::*)() const>, base::WeakPtr<base::CancelableCallback<void ()> > const&) + 81 at bind_internal.h:391
    frame #16: 0x000000010ee984d5 Chromium Framework`base::internal::Invoker<1, base::internal::BindState<base::internal::RunnableAdapter<void (base=0x00007f9cb3e19af0)>::*)() const>, void (base::CancelableCallback<void ()> const*), void (base::WeakPtr<base::CancelableCallback<void ()> >)>, void (base::CancelableCallback<void ()> const*)>::Run(base::internal::BindStateBase*) + 101 at bind_internal.h:475
    frame #17: 0x000000011352848f Chromium Framework`base::Callback<void (this=0x0000000138c69a40)>::Run() const + 63 at callback.h:396
    frame #18: 0x000000010ca342c1 Chromium Framework`base::debug::TaskAnnotator::RunTask(this=0x00007f9cb3c0f548, queue_function=0x0000000117e22cd2, run_function=0x0000000117e22ce8, pending_task=0x0000000138c69a28) + 977 at task_annotator.cc:63
    frame #19: 0x000000010caf2d50 Chromium Framework`base::MessageLoop::RunTask(this=0x00007f9cb3c0f3f0, pending_task=0x0000000138c69a28) + 640 at message_loop.cc:436
    frame #20: 0x000000010caf2ed9 Chromium Framework`base::MessageLoop::DeferOrRunPendingTask(this=0x00007f9cb3c0f3f0, pending_task=0x0000000138c69a28) + 89 at message_loop.cc:446
    frame #21: 0x000000010caf3133 Chromium Framework`base::MessageLoop::DoWork(this=0x00007f9cb3c0f3f0) + 323 at message_loop.cc:554
    frame #22: 0x000000010ca0242b Chromium Framework`base::MessagePumpCFRunLoopBase::RunWork(this=0x00007f9cb3c0f570) + 107 at message_pump_mac.mm:325
    frame #23: 0x000000010ca018cb Chromium Framework`base::MessagePumpCFRunLoopBase::RunWorkSource(info=0x00007f9cb3c0f570) + 43 at message_pump_mac.mm:303
    frame #24: 0x00007fff8c01d661 CoreFoundation`__CFRUNLOOP_IS_CALLING_OUT_TO_A_SOURCE0_PERFORM_FUNCTION__ + 17
    frame #25: 0x00007fff8c00f7ed CoreFoundation`__CFRunLoopDoSources0 + 269
    frame #26: 0x00007fff8c00ee1f CoreFoundation`__CFRunLoopRun + 927
    frame #27: 0x00007fff8c00e838 CoreFoundation`CFRunLoopRunSpecific + 296
    frame #28: 0x000000010ca02aac Chromium Framework`base::MessagePumpCFRunLoop::DoRun(this=0x00007f9cb3c0f570, delegate=0x00007f9cb3c0f3f0) + 76 at message_pump_mac.mm:538
    frame #29: 0x000000010ca02070 Chromium Framework`base::MessagePumpCFRunLoopBase::Run(this=0x00007f9cb3c0f570, delegate=0x00007f9cb3c0f3f0) + 128 at message_pump_mac.mm:235
    frame #30: 0x000000010caf27f9 Chromium Framework`base::MessageLoop::RunHandler(this=0x00007f9cb3c0f3f0) + 249 at message_loop.cc:405
    frame #31: 0x000000010cb4c6b5 Chromium Framework`base::RunLoop::Run(this=0x0000000138c6ac00) + 85 at run_loop.cc:55
    frame #32: 0x000000010caf1d6f Chromium Framework`base::MessageLoop::Run(this=0x00007f9cb3c0f3f0) + 47 at message_loop.cc:298
    frame #33: 0x000000010cbb58f7 Chromium Framework`base::Thread::Run(this=0x00007f9cb3daa140, message_loop=0x00007f9cb3c0f3f0) + 39 at thread.cc:174
    frame #34: 0x000000010cbb5b9b Chromium Framework`base::Thread::ThreadMain(this=0x00007f9cb3daa140) + 539 at thread.cc:228
    frame #35: 0x000000010cba1290 Chromium Framework`base::(anonymous namespace)::ThreadFunc(params=0x00007fff5495bac0) + 288 at platform_thread_posix.cc:80
    frame #36: 0x00007fff8f5d62fc libsystem_pthread.dylib`_pthread_body + 131
    frame #37: 0x00007fff8f5d6279 libsystem_pthread.dylib`_pthread_start + 176
    frame #38: 0x00007fff8f5d44b1 libsystem_pthread.dylib`thread_start + 13