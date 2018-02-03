Just a small code snippet I used to test this. This method will get called whenever a property changes, so putting it inbetween preprocessor directives, we can make sure it only gets executed when the values are changed via the UE Editor.

Inside you can gather all components of the class and then check via property name on what variable the change occured. 

Using the GET_MEMBER_NAME_CHECKED, when comparing the member name is actually a neat trick to prevent your code from running correctly due to you refactoring your variable names. GET_MEMBER_NAME_CHECKED will return the member name (e.g. member "Lid" from class "AScrewJoint") only if it exists. Otherwise you'll get a compile time error.

    #if WITH_EDITOR
    void AScrewJoint::PostEditChangeProperty(struct FPropertyChangedEvent& PropertyChangedEvent)
    {
		// Get all screw joint components
		TArray<UActorComponent*> ScrewJointComponents;
		GetComponents(ScrewJointComponents);

		// Get name of the property that was changed
		FName PropertyName = (PropertyChangedEvent.Property != nullptr) ? PropertyChangedEvent.Property->GetFName() : NAME_None;

		if (PropertyName == GET_MEMBER_NAME_CHECKED(AScrewJoint, Lid))
		{
			if (GEngine) {
				GEngine->AddOnScreenDebugMessage(-1, 15.0f, FColor::Red, TEXT("Lid Set"));
                        }
		}
		else if (PropertyName == GET_MEMBER_NAME_CHECKED(AScrewJoint, Container))
		{
			if (GEngine) {
				GEngine->AddOnScreenDebugMessage(-1, 15.0f, FColor::Red, TEXT("Container Set"));
                        }
		}
    }
    #endif

