content::CompositorOutputSurface::SwapBuffers(cc::CompositorFrame*)
cc::DelegatingRenderer::SwapBuffers(cc::CompositorFrameMetadata const&) 
cc::LayerTreeHostImpl::SwapBuffers(cc::LayerTreeHostImpl::FrameData const&) 
cc::ThreadProxy::DrawSwapInternal(bool) 
cc::ThreadProxy::ScheduledActionDrawAndSwapIfPossible()
cc::ThreadProxy::ScheduledActionDrawAndSwapIfPossible() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/d_proxy.cc:1060
cc::Scheduler::DrawAndSwapIfPossible() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../cc/scheduler/scheduler.cc:662
cc::Scheduler::ProcessScheduledActions() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../cc/scheduler/scheduler.
cc::Scheduler::OnBeginImplFrameDeadline() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../cc/scheduler/scheduler.
base::internal::RunnableAdapter<void (cc::Scheduler::*)()>::Run(cc::Scheduler*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/rnal.h:185
base::internal::InvokeHelper<true, void, base::internal::RunnableAdapter<void (cc::Scheduler::*)()>, void (base::WeakPtr<cc::Scheduler> const&)>::MakeItSo(base::internal::RunnableAdapter<void (cc::Scheduler::*)()>, base::WeakPtr<cc::Scheduler> const&) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/bind_internal.h:391
base::internal::Invoker<1, base::internal::BindState<base::internal::RunnableAdapter<void (cc::Scheduler::*)()>,
base::Callback<void ()>::Run() const at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/callback.h:396
base::CancelableCallback<void ()>::Forward() const at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/
base::internal::RunnableAdapter<void (base::CancelableCallback<void ()>::*)() const>::Run(base::CancelableCallback<void ()> 
base::internal::InvokeHelper<true, void, base::internal::RunnableAdapter<void (base::CancelableCallback<void ()>::*)() const>, CancelableCallback<void ()> > const&)>::MakeItSo(base::internal::RunnableAdapter<void (base::CancelableCallback<void ()>::*)() ::CancelableCallback<void ()> > const&) 
base::internal::Invoker<1, base::internal::BindState<base::internal::RunnableAdapter<void (base::CancelableCallback<void se::CancelableCallback<void ()> const*), void (base::WeakPtr<base::CancelableCallback<void ()> >)>, void (base::CancelableCallbackse::internal::BindStateBase*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/bind_internal.h:475
base::Callback<void ()>::Run() const at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/callback.h:396
base::debug::TaskAnnotator::RunTask(char const*, char const*, base::PendingTask const&) at /Users/rahulg/Desktop/Blink/rahul_dev/ebug/task_annotator.cc:63
base::MessageLoop::RunTask(base::PendingTask const&) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/cc:436
base::MessageLoop::DeferOrRunPendingTask(base::PendingTask const&) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../loop.cc:446
base::MessageLoop::DoWork() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/message_loop/message_loop.cc:554
base::MessagePumpCFRunLoopBase::RunWork() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/message_loop/
base::MessagePumpCFRunLoopBase::RunWorkSource(void*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/message_loop/message_pump_mac.mm:303
base::MessagePumpCFRunLoop::DoRun(base::MessagePump::Delegate*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/mac.mm:538
base::MessagePumpCFRunLoopBase::Run(base::MessagePump::Delegate*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../pump_mac.mm:235
base::MessageLoop::RunHandler() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/message_loop/message_loop.cc:405
base::RunLoop::Run() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/run_loop.cc:55
base::MessageLoop::Run() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/message_loop/message_loop.cc:298
base::Thread::Run(base::MessageLoop*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/threading/thread.cc:174
base::Thread::ThreadMain() at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/threading/thread.cc:228
base::(anonymous namespace)::ThreadFunc(void*) at /Users/rahulg/Desktop/Blink/rahul_dev/src/out/Debug/../../base/threading/0
_pthread_body ()
_pthread_start ()
thread_start ()