There are 4 types of property interceptors; _IPropertyGetterInterceptor_, _IPropertySetterInterceptor_, _ILockablePropertyGetterInterceptor_ and _ILockablePropertySetterInterceptor_.<br/>
The setter and getter interceptors can be combined into one attribute if an interceptor is required to intercept both getter and setter. The property interceptor is only applicable to auto-properties.
# Example
A sample implementation of a getter and setter interceptor.
```c#
    [AttributeUsage(AttributeTargets.Property, AllowMultiple = false, Inherited = false)]
    public class InterceptorGetAttribute : Attribute, IPropertyGetterInterceptor, IPropertySetterInterceptor
    {
        public void OnException(Exception e)
        {
        }

        public void OnExit()
        {
        }

        public void OnGet(PropertyInterceptionInfo propertyInterceptionInfo, object value)
        {
            if (value == null || value.ToString() == "Hello")
                propertyInterceptionInfo.SetValue("New String");
        }

        public bool OnSet(PropertyInterceptionInfo propertyInterceptionInfo, object oldValue, object newValue)
        {
            if (ComparerUtils.Equals(oldValue, newValue))
                return true;

            return false;
        }
    }
```
Your code:
```c#
    public class SampleClass
    {
        [PropertyInterceptor]
        public string SampleProperty { get; private set; }
    }
```
What gets compiled:
```c#
    public class SampleClass
    {
        [DebuggerBrowsable(DebuggerBrowsableState.Never)]
        private PropertyInterceptionInfo <SampleProperty>k_propertyinterceptioninfo;

        public string SampleProperty
        {
            get
            {
                PropertyInterceptorAttribute propertyInterceptorAttribute = new PropertyInterceptorAttribute();
                string __var_0;
                try
                {
                    propertyInterceptorAttribute.OnGet(this.<SampleProperty>k_propertyinterceptioninfo, this.<SampleProperty>k__BackingField);
                    __var_0 = this.<SampleProperty>k__BackingField;
                }
                catch (Exception e)
                {
                    propertyInterceptorAttribute.OnException(e);
                    throw;
                }
                finally
                {
                    propertyInterceptorAttribute.OnExit();
                }
                return __var_0;
            }
            private set
            {
                PropertyInterceptorAttribute propertyInterceptorAttribute = new PropertyInterceptorAttribute();
                try
                {
                    if (!propertyInterceptorAttribute.OnSet(this.<SampleProperty>k_propertyinterceptioninfo, this.<SampleProperty>k__BackingField, value))
                    {
                        this.<SampleProperty>k__BackingField = value;
                    }
                }
                catch (Exception e)
                {
                    propertyInterceptorAttribute.OnException(e);
                    throw;
                }
                finally
                {
                    propertyInterceptorAttribute.OnExit();
                }
            }
        }

        public SampleClass()
        {
            this.<SampleProperty> k_propertyinterceptioninfo = new PropertyInterceptionInfo(
                MethodBase.GetMethodFromHandle(methodof(SampleClass.get_SampleProperty()).MethodHandle, typeof(SampleClass).TypeHandle), 
                MethodBase.GetMethodFromHandle(methodof(SampleClass.set_SampleProperty(string)).MethodHandle, typeof(SampleClass).TypeHandle), 
                "SampleProperty", 
                typeof(string), 
                this, 
                null, 
                new Action<object>(this.<SampleProperty>m_setteraction));
        }

        private void <SampleProperty>m_setteraction(object value)
        {
            this.<SampleProperty>k__BackingField = Convert.ToString(value);
        }
    }
```
Types that implements the IEnumerable<> interface will also have a specialized implementation in the setter action method.<br/>
For example in the case of the following:
```c#
    [PropertyInterceptor]
    public List<string> Property { get; set; }
```
This is whats gets compiled for the setter action:
```c#
    private void <Property>m_setteraction(object value)
    {
        this.<Property>k__BackingField.TryDispose();

        if (value == null)
        {
            this.<Property>k__BackingField = null;
        }
        else if (value is List<string>)
        {
            this.<Property>k__BackingField = (value as List<string>);
        }
        else
        {
            if (this.<Property>k__BackingField == null)
            {
                this.<Property>k__BackingField = new List<string>();
            }

            this.<Property>k__BackingField.AddRange((value as IEnumerable).Cast<string>());
        }
    }
```