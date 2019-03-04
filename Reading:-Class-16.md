#Read

	• Node Event Emitters Explained
		○ Emitter can be called .once() or .on()
			§ .once() will only trigger once, obv.
			§ All functions attached to specific event are called synchronously
	• Event Driven Programming
		○ Easy example is the web browser - clicking on anything, or pressing keys causes an event to be triggered
			§ Event Handler is callback function that will be called when event is triggered
		○ This article has a good breakdown of coding Event Emitters
		○ Excellent wrap-up of Object-Oriented + Event-driven

Event emitters allow programs to only refer to their own code (per OOP principles) and emit events for other programs to listen to. Thus not having to 'reach inside' another object/program to trigger a function.