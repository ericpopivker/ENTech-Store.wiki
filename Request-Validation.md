Requirements
- First do Data Annotations validation
- Then do custom validation where it is needed
- Order of validation is important
- Each Custom Validator may have dependent properties that if already failed validation, then custom validation doesn't run
- If Validation fails return list of ArgumentErrors ( PropertyName, ErrorCode, ErrorMessage).
 



Approach 1

https://github.com/JeremySkinner/FluentValidation
Need to check how unit testable
Is it better then Data Annotations?


Approach 2

        StoreRegisterCommand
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