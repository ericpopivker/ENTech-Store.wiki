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