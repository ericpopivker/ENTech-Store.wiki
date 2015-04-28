`
StoreRegisterCommand
{
        Execute()
        {
               ValidateRequest
               ExecuteInternal
        }   

        ValidateRequest()
        {
             validators = GetRequestValidators();
             _requestValidatorService.Execute(validators);
        }


        GetRequestValidators
        {
             
            validator = _validatorFactory.Create<DataAnnotationsValidator>();
             

                       
            reqValidators.Add
                     new RequestValidator<
 
        }
}

//Low level validator.  May have dependencies on other services, etc..
//In IoC containter resolved through ValidatorFactory
IValidator<TValidatorResult, TValidatorOptions>
{
      TValidatorResult Validate(TValidatorOptions)
}


IRequestValidator
{
     //Properties that need to be valid before performing validation. If not valid than skipped
     DependentProperties 
     TargetProperties   //Properties that are getting validated. Usually just one
     
     Validate();   //returns dictionary of Properties and errors
}
'