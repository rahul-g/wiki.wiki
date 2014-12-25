#0	0x0000000116e90876 in content::CompositorOutputSurface::SwapBuffers(cc::CompositorFrame*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../content/renderer/gpu/compositor_output_surface.cc:159
#1	0x000000010ec9d820 in cc::DelegatingRenderer::SwapBuffers(cc::CompositorFrameMetadata const&) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../cc/output/delegating_renderer.cc:105
#2	0x000000010eeccfb0 in cc::LayerTreeHostImpl::SwapBuffers(cc::LayerTreeHostImpl::FrameData const&) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../cc/trees/layer_tree_host_impl.cc:1631
#3	0x000000010ef3a38e in cc::ThreadProxy::DrawSwapInternal(bool) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../cc/trees/thread_proxy.cc:1027
#4	0x000000010ef3ab7a in cc::ThreadProxy::ScheduledActionDrawAndSwapIfPossible() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../cc/trees/thread_proxy.cc:1059
#5	0x000000010ef3abec in non-virtual thunk to cc::ThreadProxy::ScheduledActionDrawAndSwapIfPossible() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../cc/trees/thread_proxy.cc:1060
#6	0x000000010ee5bc1f in cc::Scheduler::DrawAndSwapIfPossible() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../cc/scheduler/scheduler.cc:662
#7	0x000000010ee58458 in cc::Scheduler::ProcessScheduledActions() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../cc/scheduler/scheduler.cc:703
#8	0x000000010ee570c2 in cc::Scheduler::OnBeginImplFrameDeadline() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../cc/scheduler/scheduler.cc:640
#9	0x000000010ee609ee in base::internal::RunnableAdapter<void (cc::Scheduler::*)()>::Run(cc::Scheduler*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/bind_internal.h:185
#10	0x000000010ee60891 in base::internal::InvokeHelper<true, void, base::internal::RunnableAdapter<void (cc::Scheduler::*)()>, void (base::WeakPtr<cc::Scheduler> const&)>::MakeItSo(base::internal::RunnableAdapter<void (cc::Scheduler::*)()>, base::WeakPtr<cc::Scheduler> const&) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/bind_internal.h:391
#11	0x000000010ee607d5 in base::internal::Invoker<1, base::internal::BindState<base::internal::RunnableAdapter<void (cc::Scheduler::*)()>, void (cc::Scheduler*), void (base::WeakPtr<cc::Scheduler>)>, void (cc::Scheduler*)>::Run(base::internal::BindStateBase*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/bind_internal.h:475
#12	0x000000011352848f in base::Callback<void ()>::Run() const at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/callback.h:396
#13	0x000000010ee97fbc in base::CancelableCallback<void ()>::Forward() const at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/cancelable_callback.h:106
#14	0x000000010ee986ee in base::internal::RunnableAdapter<void (base::CancelableCallback<void ()>::*)() const>::Run(base::CancelableCallback<void ()> const*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/bind_internal.h:205
#15	0x000000010ee98591 in base::internal::InvokeHelper<true, void, base::internal::RunnableAdapter<void (base::CancelableCallback<void ()>::*)() const>, void (base::WeakPtr<base::CancelableCallback<void ()> > const&)>::MakeItSo(base::internal::RunnableAdapter<void (base::CancelableCallback<void ()>::*)() const>, base::WeakPtr<base::CancelableCallback<void ()> > const&) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/bind_internal.h:391
#16	0x000000010ee984d5 in base::internal::Invoker<1, base::internal::BindState<base::internal::RunnableAdapter<void (base::CancelableCallback<void ()>::*)() const>, void (base::CancelableCallback<void ()> const*), void (base::WeakPtr<base::CancelableCallback<void ()> >)>, void (base::CancelableCallback<void ()> const*)>::Run(base::internal::BindStateBase*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/bind_internal.h:475
#17	0x000000011352848f in base::Callback<void ()>::Run() const at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/callback.h:396
#18	0x000000010ca342c1 in base::debug::TaskAnnotator::RunTask(char const*, char const*, base::PendingTask const&) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/debug/task_annotator.cc:63
#19	0x000000010caf2d50 in base::MessageLoop::RunTask(base::PendingTask const&) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/message_loop/message_loop.cc:436
#20	0x000000010caf2ed9 in base::MessageLoop::DeferOrRunPendingTask(base::PendingTask const&) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/message_loop/message_loop.cc:446
#21	0x000000010caf3133 in base::MessageLoop::DoWork() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/message_loop/message_loop.cc:554
#22	0x000000010ca0242b in base::MessagePumpCFRunLoopBase::RunWork() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/message_loop/message_pump_mac.mm:325
#23	0x000000010ca018cb in base::MessagePumpCFRunLoopBase::RunWorkSource(void*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/message_loop/message_pump_mac.mm:303
#24	0x00007fff8c01d661 in __CFRUNLOOP_IS_CALLING_OUT_TO_A_SOURCE0_PERFORM_FUNCTION__ ()
#25	0x00007fff8c00f7ed in __CFRunLoopDoSources0 ()
#26	0x00007fff8c00ee1f in __CFRunLoopRun ()
#27	0x00007fff8c00e838 in CFRunLoopRunSpecific ()
#28	0x000000010ca02aac in base::MessagePumpCFRunLoop::DoRun(base::MessagePump::Delegate*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/message_loop/message_pump_mac.mm:538
#29	0x000000010ca02070 in base::MessagePumpCFRunLoopBase::Run(base::MessagePump::Delegate*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/message_loop/message_pump_mac.mm:235
#30	0x000000010caf27f9 in base::MessageLoop::RunHandler() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/message_loop/message_loop.cc:405
#31	0x000000010cb4c6b5 in base::RunLoop::Run() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/run_loop.cc:55
#32	0x000000010caf1d6f in base::MessageLoop::Run() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/message_loop/message_loop.cc:298
#33	0x000000010cbb58f7 in base::Thread::Run(base::MessageLoop*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/threading/thread.cc:174
#34	0x000000010cbb5b9b in base::Thread::ThreadMain() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/threading/thread.cc:228
#35	0x000000010cba1290 in base::(anonymous namespace)::ThreadFunc(void*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/threading/platform_thread_posix.cc:80
#36	0x00007fff8f5d62fc in _pthread_body ()
#37	0x00007fff8f5d6279 in _pthread_start ()
#38	0x00007fff8f5d44b1 in thread_start ()
