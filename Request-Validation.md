Requirements
- Do Request Validation before execute
- Should be able to do simple validation like Required, MaxSize
- Also complex validation like Unique name


For POC
- Validate ProductCreateRequest
-- 
 



Approach 1

https://github.com/JeremySkinner/FluentValidation
Need to check how unit testable
Is it better then Data Annotations?


Approach 2

        StoreCreateCommand
	{
			Execute()
			{
				   ValidateRequest
				   ExecuteInternal
			}   

			ValidateRequest()
			{
				ValidateDataAnnotations
                                ValidateCustom1
                                ValidateCustom2
                                ValidateCustom3
			}
       }

       
       IValidator  //May have dependencies on other services
       {
           Validate();
       }
			

       IRequestValidator
       {
          Validate();
       }


       DataAnnotationsRequestValidator : IRequestValidator
       {
          Validate();
       }

       SinglePropertyRequestValidator : IRequestValidator
       {
          DependentProperties
          TargetProperty
          Validate();
       }

       MultiPropertyRequestValidator : IRequestValidator
       {
          DependentProperties
          TargetProperties
          Validate();
       }
          
       RequestValidatorService
       {
           Validate(List of IRequestValidator);
       }
        
       ValidatorFactory
       {
           IValidator Create();  //Uses IOC COntainer
       }