## Registration / Lifetimes

### Registration API

TinyIoC supports named and unnamed registrations:

	container.Register<MyConcreteType>(); // Unnamed
	container.Register<MyConcreteType>("Name"); // Named

You can also specify a factory delegate, or an already constructed instance:

	// Specifying a factory delegate
	container.Register<MyConcreteType>((c,p) => MyConcreteType.GetNew());

	// Specifying an already constructed instance
	var inst = MyConcreteType.GetNew();
	container.Register<IMyInterface, MyConcreteType>(instance); 

By default TinyIoC uses the "greediest" constructor it can satisfy (i.e. the one with the most parameters), but this behavior can be overridden to a specific constructor during registration:

	// This example forces this overload:
	// public MyConcreteType(IMyInterface dependency, int property1, string property2)
	container.Register<MyConcreteType>()
	.UsingConstructor(() => new MyConcreteType(null as IMyInterface, 1, ""));

### Lifetimes
