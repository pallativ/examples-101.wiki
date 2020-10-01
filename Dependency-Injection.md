**Dependency Injection **
In ASP.NET - There are two ways we can use dependency injection in to a ASPX page.
1. Constructor Dependency.
``` 
        /// <summary>
        ///  Constructor Injection....
        /// </summary>
        public Contact(IBusinessService businessService)
        {
            this.businessService = businessService;
        }
```

2. Using Dependency attributes.

```  /// <summary>
        ///  Injecting Dependency using Dependency Attributes...
        /// </summary>
        [Dependency]
        public IPersonService personService { get; set; }
```

But the preferred one using the first option.
