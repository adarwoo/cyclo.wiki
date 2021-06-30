# About the template tests
This project 'raison d'etre' is to tests C++ features in an environment complete enough.
The C++ compiler from the code studio has been replaced with a fresh gcc 11.1.
It is configured as a C++17 (will switch to 2x eventually).

As for the library - and since the AVR library does not come with C++ headers, the ETL project has been added.
ETL is great! It gives you pretty much the whole of the stdc++ library, with some static allocation containers, and much more.
I love it. 
So optionals, strings, string_view, circular buffer, move semantics, constexp functions - it has it all.

On top of that, FreeRTOS for the XMega.
But using a recent AWS release - so it's all there.
The pre-emptive context switch is set at 100Hz (a properly written application does not need it), and the context switch has been measured at 14us on a CPU clocked at 32MHz. Not bad, that's .14% of the total time for the pre-emption. So interrupts etc.. could incur a 14us context switch time.

Tuned the port to work with ASF. What would you do without ASF on the Atmel.
Minor patches were added to the ASF library (making some interrupt handler 'weak') etc.

Now the objective is to write a wrapper for FreeRTOS static tasks in a very C++2x way - but using C++17.
The idea is to template the class as to allow writting this:

 // These will use bss space.
 auto gui_manager = GuiManager();
 auto gui_task = rtos::Task<gui_manager, GuiManager::run, rtos::priority_t::normal>();

 int main()
 {
   gui_task.start();
   rtos::start_scheduler();
 }


