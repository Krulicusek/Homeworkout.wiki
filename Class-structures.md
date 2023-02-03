# Application code review

After successful [build HomeWorkout Backend](https://github.com/Krulicusek/Homeworkout/wiki/Configuration-IDE#3-compile-and-run-homeworkout-backend), you can use Swagger in your web browser:

![obraz](https://user-images.githubusercontent.com/73018121/216561807-60ea6352-4ed3-492a-8b6e-bf81ff014676.png)

# Main definitions for classes HomeWorkoutModels:

## Account
### Account register class in **_RegistrationModel.cs_**:

Variable | Type
-- | --
FirstName| string
LastName| string
Gender | string
Email| string
Role| string
Password| string
Confirmed| string

(All variables are required)

Method of sending data: **POST**

### Account login class in **_LoginDto.cs_**:
Variable | Type
-- | --
Email | string
Password | string

(All variables are required)

Method of sending data: **POST**

***

## Excercise
### ExcerciseModels Class in **_ExcerciseModel.cs_**

Variable | Type
-- | --
Id| int
Name| string
Tag| string
Description| string
ImageSource| string

Methods used: **GET, POST, DELETE, PUT**

### HomeWorkModel Class in **_HomeWorkModel.cs_**

Variable | Type
-- | --
Id| int
PlaceInSequence| int
NumberOfTimes| int
Seconds| int
ExerciseModelId| int _(ForeignKey ExerciseModel)_


### HomeWorkSequence Class in **_HomeWorkSequenceModel.cs_**

Variable | Type
-- | --
Id| int
UserId| int
EstimatedTimeInMinutes| int
HomeworkICollection| ICollection < HomeworkModel >

Methods used: **GET, POST, DELETE, PUT**

## User
### User class in **_User.cs_**
Variable | Type
-- | --
FirstName| string
LastName| string
Gender | string
PasswordHash| string
Email| string
Role| string
PhysioId| int _nullable = true_

### UserBasicDetail class in **_UserBasicDetail.cs_**
Variable | Type
-- | --
Id| int
Name| string
Surname| string
Email| string
Role| string
Token| string
PhysioId| string

**Additional methods:**
```csharp
        public UserBasicDetail(User user)
        {
            this.Id = user.Id.ToString();
            this.Name = user.FirstName;
            this.Surname = user.LastName;
            this.Email = user.Email;
            this.Role = user.Role;
            this.PhysioId= user.PhysioId.ToString();
        }
```



