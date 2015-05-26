## .NET INotifyPropertyChanged objects dependent properties automatic calculation
### WPF MVVM motivation example
Lets start discussing the subject with a motivation example in the WPF MVVM field.
WPF has a strong featured binding system. Developer can create xaml for a view, fill it with bindings to view model properties and than forget about that view. Most of the UI logic can be done over the view model and automatically transmitted onto the view through the binding mechanism. In such scenario the view model acts like a state of the view being its proxy for the UI logic layer. So, when some property of the model is being changed the corresponding view property is changing as well. It's achieved with the WPF binding system which observes a view model and view property changes and synchronizes them with each other. 
The usual way for view model to notify an observer (binding in our case) that some property has been changed is to raise PropertyChanged event putting the name of the changed property as an event arg parameter. That event is a part of  [INotifyPropertyChanged](http://msdn.microsoft.com/en-us/library/system.componentmodel.inotifypropertychanged(v=vs.110).aspx) interface therefore view model needs to implement it.

Lets see this concept in action. We'll start with an easy view model. Lets define a view model that presents some kind of Order and contains two properties Price and Quantity. Suppose that both properties are mutable and need to support change notifications. So, the code is:

```C#
    public class Order : INotifyPropertyChanged
    {
        private decimal _price;
        private int _quantity;
       
        public decimal Price
        {
            get { return _price; }
            set
            {
                if (value == _price) return;
                _price = value;
                OnPropertyChanged();
            }
        }

        public int Quantity
        {
            get { return _quantity; }
            set
            {
                if (value == _quantity) return;
                _quantity = value;
                OnPropertyChanged();
            }
        }

        public event PropertyChangedEventHandler PropertyChanged;

        protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = null)
        {
            var handler = PropertyChanged;
            if (handler != null) handler(this, new PropertyChangedEventArgs(propertyName));
        }
    }
```
Lets also assume that we have a view that represents the order as two text blocks. Their Text properties are bound to the Price and Quantity respectively.
```xaml
<TextBlock Text="{Binding Price, StringFormat='Price: {0}'}" />
<TextBlock Text="{Binding Quantity, StringFormat='Quantity: {0}'}" />
```
At the moment of Price or Quantity changing the corresponding text block binding gets PropertyChanged notification and fills the Text property with a new value. So, up to now things are pretty easy and straightforward. 

But lets just complicate the example a bit. Lets add a new property Cost to the view model which depends on Price and Quantity as Cost = Price * Quantity
```C#
        public int Cost
        {
            get { return _price * _quantity; }
        }
```
and new text block:
```xaml
<TextBlock Text="{Binding Cost, StringFormat='Cost: {0}'}" />
```
Now, any WPF newbie would probably expect that the third text block would be updated with the former ones.
Of course, it doesn't happen since there's no Cost PropertyChanged notification raised.

### Possible solutions
The solution seems to be pretty easy. We just need to either raise Cost PropertyChanged event from both Price and Quantity setters or update the Cost value from that places (and therefore raise PropertyChanged from the Cost setter). You can see that approaches on the following figures:
```C#
//Raise Cost PropertyChanged from both Price and Quantity setters.
 public class Order : INotifyPropertyChanged
    {
        private decimal _price;
        private int _quantity;
       
        public decimal Price
        {
            get { return _price; }
            set
            {
                if (value == _price) return;
                _price = value;
                OnPropertyChanged();
                OnPropertyChanged("Cost");
            }
        }

        public int Quantity
        {
            get { return _quantity; }
            set
            {
                if (value == _quantity) return;
                _quantity = value;
                OnPropertyChanged();
                OnPropertyChanged("Cost");
            }
        }
        public int Cost
        {
            get { return _price * _quantity; }
        }

        public event PropertyChangedEventHandler PropertyChanged;

        protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = null)
        {
            var handler = PropertyChanged;
            if (handler != null) handler(this, new PropertyChangedEventArgs(propertyName));
        }
    }
```
 ```C#
//Update Cost from both Price and Quantity setters.
 public class Order : INotifyPropertyChanged
    {
        private decimal _price;
        private int _quantity;
       
        public decimal Price
        {
            get { return _price; }
            set
            {
                if (value == _price) return;
                _price = value;
                OnPropertyChanged();
                Cost = _price * _quantity;
            }
        }

        public int Quantity
        {
            get { return _quantity; }
            set
            {
                if (value == _quantity) return;
                _quantity = value;
                OnPropertyChanged();
                Cost = _price * _quantity;
            }
        }
        public int Cost
        {
            get { return _cost; }
            private set
            {
                if (value == _cost) return;
                _cost = value;
                OnPropertyChanged();            
            }
        }

        public event PropertyChangedEventHandler PropertyChanged;

        protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = null)
        {
            var handler = PropertyChanged;
            if (handler != null) handler(this, new PropertyChangedEventArgs(propertyName));
        }
    }
```
In fact both approaches are not quite good from the architectural point of view. We inverse the true logical dependency of Cost from Price and Quantity making Quantity and Price responsible for updating the Cost. This violates the [SRP](http://en.wikipedia.org/wiki/Single_responsibility_principle) on a micro level since now previously independent and easy to implement properties should be familiar with the existence of other properties and their implementation to be able to update them correctly.

Another disadvantage is the technical one. There might be very complicated connections between properties like properties that are dependent on properties which are dependent themselves. Or when a property depends on some collection items properties like TotalQuantity = Orders.Sum(o => o.Quantity). Or when a property depends on an inner object properties (i.e. on a "property chain") like DiscountSum = Order.Sum * Order.Discount.Percent / 100.
It's quite hard to manually support updating of such properties in this cases.

For instance, in the case when TotalQuantity depends on Orders collection items developer needs to make a lot of routine actions:
* Subscribe to observable collection change events (from [INotifyCollectionChanged](https://msdn.microsoft.com/en-us/library/system.collections.specialized.inotifycollectionchanged(v=vs.110).aspx) interface).
* Subscribe to  property change event of each collection element to handle changing of individual item quantity.
* Maintain subscriptions: unsubscribe from item property change event when it has been removed from a collection and subscribe to any newly added item.

So, to simplify this work and to make dependencies declarative _DependenciesTracker_ can be used.

### DependenciesTracker.

DependenciesTracking is a .NET library that implements the tracking of dependent property values (i.e. updating them at the moment of changing the properties they depend on) and provides declarative way of setting up dependencies. It's a pretty lightweight library.
None of the creating any kind of property wrappers (ObservableProperty&lt;TProperty&gt;, Independent&lt;TProperty&gt; and so on), deriving view model from any special base class, marking properties with any special attribute should be done by a developer to get the tracking worked. Also the implementation isn't based on any kind of post build assembly rewriting.

Lets see _DependenciesTracker_ in action.

We just need to make two easy things to start tracking of view model dependent properties.

1. Define class dependencies.

2. Start tracking dependencies for a particular instance at an appropriate time (usually in a constructor).

#### Simple property dependencies
Lets rewrite our Order class with _DependenciesTracker_.
 ```C#
  public class Order : INotifyPropertyChanged
    {
        private decimal _price;
        private int _quantity;
        private decimal _cost;   

        public decimal Price
        {
            get { return _price; }
            set
            {
                if (value == _price) return;
                _price = value;
                OnPropertyChanged();
            }
        }

        public int Quantity
        {
            get { return _quantity; }
            set
            {
                if (value == _quantity) return;
                _quantity = value;
                OnPropertyChanged();
            }
        }

        public decimal Cost
        {
            get { return _cost; }
            private set
            {
                if (value == _cost) return;
                _cost = value;
                OnPropertyChanged();
            }
        }

        //Define static "dependencies map" which stores class dependencies
        private static readonly IDependenciesMap<Order> _dependenciesMap = new DependenciesMap<Order>();

        static Order()
        {            
           //Define dependency in a declarative manner
            _dependenciesMap.AddDependency(o => o.Cost, o => o.Price * o.Quantity, o => o.Price, o => o.Quantity)
        }

        private IDisposable _tracker;
        
        public Order()
        {
            //Start tracking dependency for the current instance
            _dependenciesMap.StartTracking(this);
        }

        public event PropertyChangedEventHandler PropertyChanged;
        
        protected void OnPropertyChanged([CallerMemberName] string propertyName = null)
        {
            var handler = PropertyChanged;
            if (handler != null) handler(this, new PropertyChangedEventArgs(propertyName));
        }
 ```

As you can see in the example above we're using the IDependenciesMap<T> interface to define and start tracking dependencies. Lets discuss it in details.
The interface looks like:
 
```C#
   public interface IDependenciesMap<T>
    {
        IDependenciesMap<T> AddDependency<U>(Expression<Func<T, U>> dependentProperty, Func<T, U> calculator, Expression<Func<T, object>> obligatoryDependencyPath, params Expression<Func<T, object>>[] dependencyPaths);

        IDependenciesMap<T> AddDependency<U>(Action<T, U> setter, Func<T, U> calculator, Expression<Func<T, object>> obligatoryDependencyPath, params Expression<Func<T, object>>[] dependencyPaths);

        IDisposable StartTracking(T trackedObject);
    }
```
In our example we've added _"Cost on Price and Quantity"_ dependency using the first version of overloaded _AddDependency_ method. It has the following parameters:

1. dependentProperty - expression which describes the dependent property (_o => o.Cost_).
2. calculator - a method that calculates the value of dependent property on a view model instance (_o => o.Price * o.Quantity_).
3. obligatoryDependencyPath and dependencyPaths - expressions that represent one or more paths on which the property depends on (_o => o.Price, o => o.Quantity_).

In the second step we've added _StartTracking_ call into the constructor - it means that the tracking of _Cost_ will start at the moment of creating a view model instance. 

Internally tracker is doing the following things on _StartTracking_:

1. Subscribing to all paths defined in map.
2. Calculating and setting initial value of dependent properties. 

The method returns [IDisposable](https://msdn.microsoft.com/en-us/library/system.idisposable) that can be used later to stop the tracking.

#### Property chain dependencies.
Lets complicate the example to see the chain dependencies in action. We'll move _Price_ and _Quantity_ into an inner object _OrderProperties_:
 ```C#
  public class OrderProperties : INotifyPropertyChanged
    {
        private int _price;
        private int _quantity;      

        public int Price
        {
            get { return _price; }
            set
            {
                if (_price != value)
                {
                    _price = value;
                    OnPropertyChanged("Price");
                }
            }
        }

        public int Quantity
        {
            get { return _quantity; }
            set
            {
                if (_quantity != value)
                {
                    _quantity = value;
                    OnPropertyChanged("Quantity");
                }
            }
        }

        public event PropertyChangedEventHandler PropertyChanged;

        protected void OnPropertyChanged(string propertyName)
        {
            PropertyChangedEventHandler handler = PropertyChanged;
            if (handler != null) handler(this, new PropertyChangedEventArgs(propertyName));
        }
    }
 ```
And we'll finally get the following implementation of _Order_ class:
 ```C#
    public class Order : INotifyPropertyChanged
    {
        private OrderProperties _properties;
        private int _cost;

        public OrderProperties Properties
        {
            get { return _properties; }
            set
            {
                if (_properties != value)
                {
                    _properties = value;
                    OnPropertyChanged("Properties");
                }
            }
        }

        public int Cost
        {
            get { return _cost; }
            private set
            {
                if (_cost != value)
                {
                    _cost = value;
                    OnPropertyChanged("Cost");
                }
            }
        }      
        
        private static readonly IDependenciesMap<Order> _map = new DependenciesMap<Order>();       

        static Order()
        {
            _map.AddDependency(o => o.Cost, o => o.Properties != null ? o.Properties.Price * o.Properties.Quantity : -1, o => o.Properties.Price, o => o.Properties.Quantity);
        }

        private IDisposable _tracker;
        
        public Order()
        {
            _tracker = _map.StartTracking(this);
        }

        public event PropertyChangedEventHandler PropertyChanged;

        protected void OnPropertyChanged(string propertyName)
        {
            PropertyChangedEventHandler handler = PropertyChanged;
            if (handler != null) handler(this, new PropertyChangedEventArgs(propertyName));
        }
    }
 ```
Now the _Cost_ will automatically be updated on change of _Price_ or _Quantity_ or of the whole _Properties_ instance.

#### Collection item dependencies.
It looks like _collection item dependency_ is the most difficult dependency for manual support. It's when a property in your view model depends on some collection item properties like _TotalQuantity = Orders.Sum(o => o.Quantity)_. It is really an effortful task to manually support such dependency. Any of collection changes (inserting, removing, replacing of elements) as well as each individual item Quantity value change should be observed and properly processed.
Fortunately, _DependenciesTracker_ supports such kind of dependency as well. Lets review the following example:
```C#
 public class Invoice : INotifyPropertyChanged
    {
        private readonly ObservableCollection<Order> _orders = new ObservableCollection<Order>();
        private decimal _totalCost;

        public ObservableCollection<Order> Orders
        {
            get { return _orders; }
        }

        public decimal TotalCost
        {
            get { return _totalCost; }
            set
            {
                if (value == _totalCost) return;
                _totalCost = value;
                OnPropertyChanged();
            }
        }
                
        private static readonly IDependenciesMap<Invoice> _dependenciesMap = new DependenciesMap<Invoice>();

        static Invoice()
        {
            _dependenciesMap.AddDependency(i => i.TotalCost, i => i.Orders.Sum(o => o.Price * o.Quantity), 
                                           i => i.Orders.EachElement().Price, i => i.Orders.EachElement().Quantity);
        }

        public Invoice()
        {
            _dependenciesMap.StartTracking(this);
        }

        public event PropertyChangedEventHandler PropertyChanged;
        
        protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = null)
        {
            PropertyChangedEventHandler handler = PropertyChanged;
            if (handler != null) handler(this, new PropertyChangedEventArgs(propertyName));
        }
    }
```
As previously, we need to set up the dependent property, the calculator and the paths the property depends on. And then just start tracking in an instance constructor. Notice that one new method _EachElement_ has been added to support transition from collection to collection item on writing dependency paths. In our example the expression _i => i.Orders.EachElement().Price_ means that _TotalCost_ depends on price of each order that is in _Orders_ collection. Constructing dependency paths is the only way of using _EachElement_ therefore it's not allowed to call that method in runtime:
```C#
 public static class CollectionExtensions
  {
    ... 
    public static T EachElement<T>(this ICollection<T> collection)
    {
      throw new NotSupportedException("Call of this method is not supported");
    }
  }
```

##### Dependency on some collection aggregate

One of the particular cases of _collection item dependency_ is the dependency on some aggregate value calculated over a collection when no one CLR property of item is used to calculate that aggregate. For example:

1. *HasNullValues = Orders.Any(o => o == null);*

2. *EvensCount = Ints.Count(i % 2 == 0)* 

In such cases you need to finish your tracking path with *EachElement* (not just with the collection):

1. *i => i.Orders.EachElement();*

2. *i => i.Ints.EachElement();*

### Competitive solutions
There are a number of solutions which are also based on automatic dependent property values calculation.
 
1. An easy (prototype) [implementation](http://www.codeproject.com/Articles/375192/WPF-The-calculated-property-dependency-problem) of attribute-based approach:
 
 ```C#
 [DependentProperty("Price", "Quantity")]
 public decimal Cost
        {
            get { return _cost; }
            private set
            {
                if (value == _cost) return;
                _cost = value;
                OnPropertyChanged();
            }
        }
 ```
 The solution:
  * Based on reflection internally.
  * Needs to derive view model from a special base class.
  * Doesn't support chain and collection dependencies.
 
2. [NotifyPropertyChangeWeaver](https://github.com/Fody/PropertyChanged) based on [Fody](https://github.com/Fody).
  ```C#
  [DependsOn("Price", "Quantity")]
  public decimal Cost { get; set; }
  ```
 The solution:
 * Based on assembly rewriting. The result IL will contain raising of Cost property change in Price and Quantity   setters.
 * Doesn't support chain and collection dependencies.

3. [PostSharp standard NotifyPropertyChanged aspect](https://www.postsharp.net/model/inotifypropertychanged).
  ```C#
  [NotifyPropertyChanged]
  public class CustomerViewModel
  {
     public CustomerModel Customer { get; set; }
     public string FullName { get { return string.Format("{0} {1} ({2})", 
                                           Customer.FirstName, Customer.LastName, Customer.Address.City); } }
  }

  [NotifyPropertyChanged]
  public class CustomerModel
  {
     public AddressModel Address { get; set; }
     public FirstName { get; set; }
     public LastName { get; set; }
  }
  ```
 The solution:
 * Based on assembly rewriting.
 * Supports chain dependencies.
 * Doesn't support collection item dependencies.
 * Doesn't recognize method dependencies like:
   
 ```C#
 [NotifyPropertyChanged]
 public class CustomerViewModel
 {
   public CustomerModel Customer { get; set; }
   
   public string FullName { get { return FormatFullName(); } }
   
   public string FormatFullName()
   {
      return string.Format("{0} {1} ({2})", 
                 Customer.FirstName, Customer.LastName, Customer.Address.City);
   }
 }
 ```
  Usually it's not a big problem but sometimes can lead to weird bugs.

4. [PostSharp Domain Toolkit NotifyPropertyChanged aspect](http://www.postsharp.net/blog/post/The-Definitive-INotifyPropertyChanged).
 * Really featured library that is able to handle many cases.
 * Based on assembly rewriting.
 * Handles dependencies on fields and methods (of the same class) as well as on properties.
 * Supports chain dependencies.
 * Emits compile time errors when encounters unsupported code constructs (like dependency on other class method).
 * Doesn't support collection item dependencies.

5. [Knockout Style observables](http://danielvaughan.org/post/Knockout-Style-Observables-in-XAML.aspx) (prototype)
 * Based on property wrappers.
 * Doesn't support chain and collection item dependencies.
 * Has verbose syntax:
 ```C#
 class ViewModel
 {
     readonly ObservableValue<string> firstName = new ObservableValue<string>("Alan");

     public ObservableValue<string> FirstName
     {
         get
         {
             return firstName;
         }
     }

    readonly ObservableValue<string> lastName = new ObservableValue<string>("Turing");

    public ObservableValue<string> LastName
    {
        get
        {
            return lastName;
        }
    }

    readonly ComputedValue<string> fullName;

    public ComputedValue<string> FullName
    {
        get
        {
            return fullName;
        }
    }

    public MainWindowViewModel()
    {
        fullName = new ComputedValue<string>(() => FirstName.Value + " " + ToUpper(LastName.Value));
    }

    string ToUpper(string s)
    {
        return s.ToUpper();
    }
 }
 ```
5. [Automatic dependencies resolver](http://www.pochet.net/blog/2010/07/02/inotifypropertychanged-automatic-dependent-property-and-nested-object-support/) based on the kind of "call stack handling" implementation.
 * Supports simple dependencies.
 * Supports chain dependencies (but implementation is not very good: it just raises change event for the whole inner object when encounters one of its property changes).
 * Needs to derive from a special class and wraps getter and setter code with special constructs:
 ```C#
 public class Person : BindableObjectBase3
 {
     private string firstName;
     private string lastName;
 
     public Person(string firstName, string lastName)
     {
         this.FirstName = firstName;
         this.LastName = lastName;
     }
 
     public string FirstName
     {
         get
         {
             using (this.GetPropertyTracker(() => this.FirstName))
             {
                 return this.firstName;
             }
         }
         set
         {
                this.SetValue(ref this.firstName, value, () => this.FirstName);
         }
     }
 
     public string LastName
     {
         get
         {
             using (this.GetPropertyTracker(() => this.LastName))
             {
                  return this.lastName;
             }
         }
         set
         {
             this.SetValue(ref this.lastName, value, () => this.LastName);
         }
    }
 
    public string FullName
    {
        get
        {
            using (this.GetPropertyTracker(() => this.FullName))
            {
                return this.FirstName + " " + this.LastName;
            }
        }
    }
 }
 ```

 