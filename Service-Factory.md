## Injecting

    class MyObject {
        @Inject
        Service service;
    }

    class MyObjectFactory {

        private ServiceFactory serviceFactory;
        private Context context;

        public MyObjectFactory(ServiceFactory serviceFactory, Context context) {
            Validate.notNull(serviceFactory);
            Validate.notNull(context);
            this.serviceFactory = serviceFactory;
            this.context = context;
        }

        public MyObject createMyObject() {
            MyObject o = new MyObject();
            serviceFactory.injectFields(o, context);
            return o;
        }
    }

## Providing

    class ProvidingObject {
        @Provide(fresh=true)
        @CurrentTime
        public TimeInterface getTime() {
           ...
        }
    }

    class MyClass {
        ...
        public void update(Object o, ServiceFactory factory, Context context) {
            factory.provideFieldsAndMethods(o, context);
        }
    }