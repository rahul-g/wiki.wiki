* ThreadProxy
* LayerTreeHostImpl
* DelegatingRenderer
* CompositorOutputSurface






* content::CompositorOutputSurface::SwapBuffers(cc::CompositorFrame*)
* cc::DelegatingRenderer::SwapBuffers(cc::CompositorFrameMetadata const&) 
* cc::LayerTreeHostImpl::SwapBuffers(cc::LayerTreeHostImpl::FrameData const&) 
* cc::ThreadProxy::DrawSwapInternal(bool) 
* cc::ThreadProxy::ScheduledActionDrawAndSwapIfPossible()
* cc::ThreadProxy::ScheduledActionDrawAndSwapIfPossible() /d_proxy.cc:1060
* cc::Scheduler::DrawAndSwapIfPossible() /Debug/../../cc/scheduler/scheduler.cc:662
* cc::Scheduler::ProcessScheduledActions() /Debug/../../cc/scheduler/scheduler.
* cc::Scheduler::OnBeginImplFrameDeadline() /Debug/../../cc/scheduler/scheduler.
* base::internal::RunnableAdapter<void (cc::Scheduler::*)()>::Run(cc::Scheduler*) /rnal.h:185
* base::internal::InvokeHelper<true, void, base::internal::RunnableAdapter<void (cc::Scheduler::*)()>, void base::WeakPtr<cc::Scheduler> const&)>::MakeItSo
* base::internal::RunnableAdapter<void (cc::Scheduler::*)()>,
* base::WeakPtr<cc::Scheduler> const&) /Debug/../../base/bind_internal.h:391
* base::Callback<void ()>::Run() const /Debug/../../base/callback.h:396
* base::CancelableCallback<void ()>::Forward() const /Debug/../../base/
* base::internal::RunnableAdapter<void (base::CancelableCallback<void ()>::*)() 
* base::internal::InvokeHelper<true, void, base::internal::RunnableAdapter<void 
* base::internal::Invoker<1, base::internal::BindState<base::internal::RunnableAdapter<void base::CancelableCallback<void se::CancelableCallback<void ()> const*), void base::WeakPtr<base::CancelableCallback<void ()> >)>, void base::CancelableCallbackse::internal::BindStateBase*) /Debug/../../base/bind_internal.h:475
* base::Callback<void ()>::Run() const /Debug/../../base/callback.h:396
* base::debug::TaskAnnotator::RunTask(char const*, char const*, base::PendingTask const&) at 
* base::MessageLoop::RunTask(base::PendingTask const&) /Debug/../../base/cc:436
* base::MessageLoop::DeferOrRunPendingTask(base::PendingTask const&) /Debug/../../loop.cc:446
* base::MessageLoop::DoWork() /Debug/../../base/message_loop/message_loop.cc:554
* base::MessagePumpCFRunLoopBase::RunWork() /Debug/../../base/message_loop/
* base::MessagePumpCFRunLoopBase::RunWorkSource(void*)
* base::MessagePumpCFRunLoop::DoRun(base::MessagePump::Delegate*) /Debug/../../base/mac.mm:538
* base::MessagePumpCFRunLoopBase::Run(base::MessagePump::Delegate*) /Debug/../../pump_mac.mm:235
* base::MessageLoop::RunHandler() /Debug/../../base/message_loop/message_loop.cc:405
* base::MessageLoop::Run() /Debug/../../base/message_loop/message_loop.cc:298
* base::Thread::Run(base::MessageLoop*) /Debug/../../base/threading/thread.cc:174
* base::Thread::ThreadMain() /Debug/../../base/threading/thread.cc:228
* base::(anonymous namespace)::ThreadFunc(void*) /Debug/../../base/threading/0
* _pthread_body ()
* _pthread_start ()
* thread_start ()