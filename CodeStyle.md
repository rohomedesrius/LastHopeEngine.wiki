**Variables - Snake Case**: variable_name

**Methods - Upper Camel Case**: MethodName

**Classes - Upper Camel Case**: ClassName

**Globals - Screaming Snake Case**: GLOBAL_NAME
  


**Code Example**:

> #define MAX_LIGHTS 8  
>  
> class ModuleRenderer3D : public Module  
> {  
> public:  
>  
> bool Start();  
> bool CleanUp();  
> void EnableVSync(bool enable);  
>  
> private:  
>  
> bool enable_antisotropic = false;  
> bool enable_depth_test = true;  
> };