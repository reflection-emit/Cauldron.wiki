Currently there are two types of method interceptors; _IMethodInterceptor_ and _ILockableMethodInterceptor_. Both interceptors are implemented needs to be implemented as an Attribute.
## Example:
The interceptor attribute implementation.
```c#
    [AttributeUsage(AttributeTargets.Method, AllowMultiple = false, Inherited = false)]
    public class InterceptorAttribute : Attribute, IMethodInterceptor
    {
        public InterceptorAttribute(string name)
        {
            this.Name = name;
        }

        public string Name { get; private set; }

        public void OnEnter(Type declaringType, object instance, MethodBase methodbase, object[] values)
        {
        }

        public void OnException(Exception e)
        {
        }

        public void OnExit()
        {
        }
    }
```
Your code:
```c#
    public class SampleClass
    {
        [Interceptor("Any valid attribute parameter types")]
        public void SampleMethod()
        {
            Debug.WriteLine("Blablablablablabla");
        }
    }
```
What gets compiled.
```c#
    public class SampleClass
    {
        [DebuggerBrowsable(DebuggerBrowsableState.Never)]
        private MethodBase <SampleMethod>k_methodbase0;

        public void SampleMethod()
        {
            if (this.<SampleMethod>k_methodbase0 == null)
            {
                this.<SampleMethod>k_methodbase0 = MethodBase.GetMethodFromHandle(methodof(SampleClass.SampleMethod()).MethodHandle, typeof(SampleClass).TypeHandle);
            }

            object[] values = new object[0];
            InterceptorAttribute interceptorAttribute = new InterceptorAttribute("Any valid attribute parameter types");

            try
            {
                interceptorAttribute.OnEnter(typeof(SampleClass), this, this.<SampleMethod>k_methodbase0, values);
                Debug.WriteLine("Blablablablablabla");
            }
            catch (Exception e)
            {
                interceptorAttribute.OnException(e);
                throw;
            }
            finally
            {
                interceptorAttribute.OnExit();
            }
        }
    }
```