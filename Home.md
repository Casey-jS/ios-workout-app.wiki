# Overview

Core Data is a framework created by Apple that allows you to create and describe model objects and their relationships to each other. One common misconception is that Core Data is essentially a fancy Apple database framework. This is not the case, and should not be treated as such. Core data is stored in the device’s memory, and the way we interact with that memory is through something called a persistent container, which has a set of objects that allow us to insert/modify/delete data from the persistent store. 


The app we will be building is a workout buddy app. The app will allow you to create workouts, which are composed of exercises, track workout time, and store the workout data in a persistent store. The user can then view their workout history from the ‘history’ tab. Additionally, users can create ‘routines’ that they can use to preload exercises into a workout. For instance, if the user typically hits back and biceps on Mondays, they can create a ‘Monday’ routine that includes curls, rows, etc. 

<img src="https://user-images.githubusercontent.com/83833670/206820355-a98dc84c-e689-46d7-994d-f68cfb1f5289.png" width="180" height="400"/>

<img src="https://user-images.githubusercontent.com/83833670/206820367-32c249d8-f1b8-41ee-9569-803ddc091030.png" width="180" height="400"/>

<img src="https://user-images.githubusercontent.com/83833670/206820380-292a52f3-e4a1-4426-944f-828b08683d95.png" width="180" height="400"/>

Note: This tutorial will assume that you are familiar with TableViews and how they work, so if you aren’t confident with using tables, please familiarize yourself with them before starting this tutorial. We won’t get into too many details of how our views are designed. Instead, we will focus on implementing the Core Data functionality to an app that already has these components set up.

# Getting Started

All you will need to implement your WorkoutBuddy app is an Apple device with Xcode. Core Data has been around since iOS 3, so as long as you’re running an emulator above that, you will be good to go. The only step for creating this app that you probably haven’t done before is checking the ‘use Core Data’ box on project creation (which is actually optional, more on that later).

![Screen Shot 2022-12-08 at 1 38 01 PM](https://user-images.githubusercontent.com/83833670/206820625-940d0536-f3cb-4f44-a0aa-5dbf9ffcd92a.png)

# Tutorial

### Understanding the Core Data Framework

When you first create your new Xcode project, if you select the ‘Use Core Data’ box, Xcode will automatically create a .xcdatamodeld file for you.

Check your file explorer, and you should see a WorkoutBuddy.xcdatamodeld file automatically created.

![Screen Shot 2022-12-08 at 1 45 55 PM](https://user-images.githubusercontent.com/83833670/206820582-936e2bf7-8fc6-4f76-94fb-0b12f216a11a.png)

This file is where you will define your project’s entities and attributes. At runtime, Core Data uses this file (which describes managed objects) to create an instance of NSManagedObjectModel (an in-memory representation of the .xcdatamodeld file). 
Note: It is not required that you check this box on creation; you could just define your project’s entities manually, but for sake of simplicity we will let Xcode do this for us. 

### Managed Objects and Entities
A managed object is a collection of Entity Description objects, which are instances of NSEntityDescription. An Entity Description describes an entity’s name, the class name used to represent the entity, and its properties (attributes and/or relationships). Here, an entity is essentially just a mapping between a database and a Swift class (or type). 

### Core Functionality
NSObjectModel - Describes the entities in the store
NSPersistentStoreCoordinator - Aggregates all of the stores
NSManagedObjectContext - This is what we will use to actually perform all of our CRUD operations on our objects. This is a property of NSPersistentContainer.

Most of our interactions with Core Data will occur through instances of NSManagedObjectContext (hereby referred to as the context).. It is the gateway through which the app can create and save data. When you ask to fetch data (more on this later), the context will work with the NSPersistentStoreCoordinator to get temporary copies of the data we have stored into memory for use. 

## Coding
Let’s start by defining our entities in the Data Model file. Start by clicking the + at the bottom of the WorkoutBuddy file to create a new entity. We will start with the WorkoutEntity. 

To keep it simple, a workout will have three attributes, a date (Date), time (String), and list of exercises (transformable type, we will get into this later). You can create an attribute by clicking the + in the attributes panel after you have created the entity.  Name each attribute and select its type. Afterwards, your file should look like this:

![Screen Shot 2022-12-08 at 5 18 54 PM](https://user-images.githubusercontent.com/83833670/206820651-3897dc8a-1c71-45f1-ab4e-9ea4f15dc8ce.png)

Next, we will define the RoutineEntity as follows:

![Screen Shot 2022-12-08 at 5 16 10 PM](https://user-images.githubusercontent.com/83833670/206820665-d8349bdc-0335-4ca0-bea2-d6532b207046.png)

As seen in the screenshot, the type that we are using for Exercises is Transformable. This is basically allowing us to store whatever we want there as long as it conforms to some rules. The style we followed was making our classes conform to NSObject and NSCoding protocols, in order to do this we first defined a new class Exercises which only contains 1 variable which is our array of Exercise objects. This class is defined as follows

```
public class Exercises: NSObject, NSSecureCoding {
    
    public static var supportsSecureCoding: Bool = true

    public var exercises: [Exercise] = []
    
    enum Key: String {
        case exercises = "exercises"
    }
    
    init(exercises: [Exercise]) {
        self.exercises = exercises
    }
    
    public func encode(with aCoder: NSCoder) {
        aCoder.encode(exercises, forKey: Key.exercises.rawValue)
    }
    
    public required convenience init?(coder aDecoder: NSCoder){
        let mExercises = aDecoder.decodeObject(forKey: Key.exercises.rawValue) as! [Exercise]
        
        self.init(exercises: mExercises)
    }
}
```

As you can see there are some differences between this and a normal class, mainly with the 2 functions at the bottom of the class, these are telling Core Data how to encode and decode this object, allowing us to store our Exercises object. We also introduce a new static variable supportsSecureCoding and set that to true. Next, our Exercise type is also defined conforming to NSSecureCoding and NSObject as follows

```
public class Exercise: NSObject, NSSecureCoding {
    
    public static var supportsSecureCoding: Bool = true
    
    var eKey: Int = -1
    var type: String = ""
    var name: String = ""
    var eSets: Int = 0
    var eReps: Int = 0
    var eTime: String = ""
    var eWeight: Int = 0
    
    enum Key:String{
        case eKey = "eKey"
        case type = "type"
        case name = "name"
        case eSets = "eSets"
        case eReps = "eReps"
        case eTime = "eTime"
        case eWeight = "eWeight"
    }
    
    // General initializer
    init(key: Int, type: String, name: String, sets: Int, reps: Int, time: String, weight: Int){
        self.eKey = key
        self.type = type
        self.name = name
        self.eSets = sets
        self.eReps = reps
        self.eTime = time
        self.eWeight = weight
    }
    
    public func encode(with aCoder: NSCoder){
        aCoder.encode(eKey, forKey: Key.eKey.rawValue)
        aCoder.encode(type, forKey: Key.type.rawValue)
        aCoder.encode(name, forKey: Key.name.rawValue)
        aCoder.encode(eSets, forKey: Key.eSets.rawValue)
        aCoder.encode(eReps, forKey: Key.eReps.rawValue)
        aCoder.encode(eTime, forKey: Key.eTime.rawValue)
        aCoder.encode(eWeight, forKey: Key.eWeight.rawValue)
    }
    
    public required convenience init?(coder aDecoder: NSCoder){
        let mKey = aDecoder.decodeInt32(forKey: Key.eKey.rawValue)
        let mType = aDecoder.decodeObject(forKey: Key.type.rawValue) as! String
        let mName = aDecoder.decodeObject(forKey: Key.name.rawValue) as! String
        let mSets = aDecoder.decodeInt32(forKey: Key.eSets.rawValue)
        let mReps = aDecoder.decodeInt32(forKey: Key.eReps.rawValue)
        let mTime = aDecoder.decodeObject(forKey: Key.eTime.rawValue) as! String
        let mWeight = aDecoder.decodeInt32(forKey: Key.eWeight.rawValue)
        
        self.init(key: Int(mKey), type: mType , name: mName , sets: Int(mSets), reps: Int(mReps), time: mTime, weight: Int(mWeight))
    }
}
```
Once again you can see that we provided Core data with means to encode and decode our custom object in the same way as before, and in this way we are able to store data types that vary from the built in types such as String, Int, Double, Etc.

### Adding to the persistent store
Now that we have our models set up, we can start implementing CRUD operations to our app.
In order to add data to our persistent store, we first need to decide where and how the data will be transferred. Luckily for us, this is made pretty simple with ManagedContext. If you navigate to the AppDelegate.swift file, you should notice that there already exists a function that sets the AppDelegate’s persistentContainer property to the WorkoutBuddy Data model:

![Screen Shot 2022-12-08 at 4 29 18 PM](https://user-images.githubusercontent.com/83833670/206820710-467ea1ca-408e-4fa6-8cb0-c1200e4551bc.png)

By accessing this property, you can now add data to the persistent container anywhere in the application! For instance, in the RoutinesViewController, you can now save the user entered routine:
```
func addRoutine(routine: Routine){
        
        // Saves new routine to Core Data
        guard let appDelegate = UIApplication.shared.delegate as? AppDelegate else { return }
        let managedContext = appDelegate.persistentContainer.viewContext

        
            let newRoutine = NSEntityDescription.entity(forEntityName: "RoutineEntity", in: managedContext)!
            
            let rout = NSManagedObject(entity: newRoutine, insertInto: managedContext) as! RoutineEntity
            let mExercises = Exercises(exercises: routine.exercises!)
            
            rout.setValue(mExercises, forKey: "exercises")
            rout.setValue(routine.name, forKey: "name")
            rout.setValue(routine.date, forKey: "date")
            rout.setValue(routine.key, forKey: "key")
        do {
            try managedContext.save()
            print("Success")
        } catch {
            print("Error saving: \(error)")
        }
        
        // Inserts new exercise into exercises list
        self.routines.insert(routine, at: 0)
        DispatchQueue.main.async {
            self.tableView.reloadData()
        }
    }
```


Here, we are creating an extension to the RoutinesViewController which will add a routine to the persistent store. The function takes in a routine (the object type, NOT the entity type). First, we must create our context by referencing our app delegate’s persistentContainer property, which has a viewContext (the context through which we will interact with the container). Then, using that context, we can create a new RoutineEntity. Next, we can simply map each of the Routine object’s properties into our RoutineEntity’s attributes (making sure that the values are the same types as the attributes described in the data model). Lastly, try to save the context.
Note: Additionally at the end, we insert the new routine into the table to be displayed.

### Fetching from the persistent store
If you look at the auto-generated RoutineEntity+CoreData class from earlier, you’ll notice that it has a fetchRequest() function:

![Screen Shot 2022-12-08 at 4 59 10 PM](https://user-images.githubusercontent.com/83833670/206820859-de58634d-efb2-42e7-9e9a-764ca901c56e.png)

In our RoutinesViewController, we can now display all of the stored routines by calling this function like so:

```
func getRoutines(){
        guard let appDelegate = UIApplication.shared.delegate as? AppDelegate else { return }
                
        let managedContext = appDelegate.persistentContainer.viewContext
                
        let fetchRequest = NSFetchRequest<NSFetchRequestResult>(entityName: "RoutineEntity")
        
        do {
           let result = try managedContext.fetch(fetchRequest)
            
            for data in result as! [NSManagedObject] {
                
                
                let mExercises = data.value(forKey: "exercises") as! Exercises
                let mName = data.value(forKey: "name") as! String
                let mDate = data.value(forKey: "date") as! Date
                let mKey = data.value(forKey: "key") as! Int
                
                let mExer = mExercises.exercises
                
                let rout = Routine(key: mKey, name: mName, date: mDate, exercises: mExer)
                
                self.routines.append(rout)
            }
            
            
            } catch {
                  
                print("Failed")
            }
    }
```


Here, we have created a function getRoutines(). First, it sets the context like normal. Then, we call the previously mentioned NSFetchRequest with the RoutineEntity passed in. Then, we try to fetch the data into “result” and loop over each entry we retrieve. Lastly, we just get the attributes and put them into local variables to display in the table.




### Deleting from the persistent store
Deleting from the store requires a bit more configuration. Think about this in terms of interacting with a SQL database; if you want to delete an element, you have to query for that specific element. Core Data uses a similar system with what are called NSPredicates, but for our purposes, we will use a simple loop instead to find the element to delete.

```
if editingStyle == .delete {
            
            guard let appDelegate = UIApplication.shared.delegate as? AppDelegate else { return }
            let managedContext = appDelegate.persistentContainer.viewContext
            let routineToDelete: Int32 = Int32(routines[indexPath.row].key!)
            
            let request = NSFetchRequest<NSFetchRequestResult>(entityName: "RoutineEntity")
            do{
                let result = try managedContext.fetch(request)
                for routine in result as! [NSManagedObject]{
                    if routine.value(forKey: "key") as! Int32 == routineToDelete{
                        managedContext.delete(routine)
                    }
                }
            } catch{
                print("Failed to find")
            }
            do{
                try managedContext.save()
            }
            catch{
                print("error deleting from core data")
            }
```

This seems like a lot of work, but when you break it down, it’s pretty straightforward. First, after getting the context as usual, we want to get the key for the routine to be deleted. Since this function runs when we try to delete a row, that row’s routine is accessible to us through the indexPath. So, we extract that routine’s key and set it as our routine to be deleted. Next, we fetch all of the RoutineEntities that are stored. Finally, iterate through all of the entities until we find the routine with our selected key, and then delete it from the managed context and save.

### Updating the persistent store
Updating the persistent store will end up using the same method as deleting, except instead of dealing with an entire entity, we will be modifying its attributes individually.
```
func replaceRoutine(routine: Routine){
        // Inserts new exercise into exercises list
        self.routines.removeAll(where: { $0.key == routine.key })
        self.routines.insert(routine, at: 0)
        guard let appDelegate = UIApplication.shared.delegate as? AppDelegate else { return }
        let managedContext = appDelegate.persistentContainer.viewContext
        
        let request = NSFetchRequest<NSFetchRequestResult>(entityName: "RoutineEntity")
        do{
            let result = try managedContext.fetch(request)
            for r in result as! [NSManagedObject]{
                if (r.value(forKey: "rKey") as! Int) == routine.key{
                    // Deletes old routine
                    managedContext.delete(r)
                    
                    // Places updated routine into context
                    let newRoutine = NSEntityDescription.entity(forEntityName: "RoutineEntity", in: managedContext)!
                    
                    let rout = NSManagedObject(entity: newRoutine, insertInto: managedContext) as! RoutineEntity
                    let mExercises = Exercises(exercises: routine.exercises!)
                    
                    rout.setValue(mExercises, forKey: "exercises")
                    rout.setValue(routine.name, forKey: "name")
                    rout.setValue(routine.date, forKey: "date")
                    rout.setValue(routine.key, forKey: "key")
                }
            }
        } catch{
            print("Failed to find")
        }
        do{
            try managedContext.save()
        }
        catch{
            print("error deleting from core data")
        }
        DispatchQueue.main.async {
            self.tableView.reloadData()
        }
    }
```

Here, we are following a pretty similar format as deleting an entry. Get the routine we want to edit, loop through each entry until we find the correct one, and then simply set its values using setValue(), making sure to pass in the values we want to set them to (routine.*).

# Further Discussion/Conclusions
As you have learned, even though core data sounds really complex with all of the NS objects being thrown around, once you actually get going with it, it’s really intuitive and actually pretty easy to use. One alternative approach to our app that could have been taken is to instead of storing a workout’s list of exercises as an attribute and using decodeObject on them, we could have created an entirely new ExerciseEntity, and created a one-to-many relationship between a WorkoutEntity and its ExerciseEntities. This method allows for a more clear definition of relationships among entities in our app, but it makes displaying all of the exercises associated with an entity a bit more tricky. Additionally, for the purposes of a demonstration, we felt it would be easier to only have to manage 2 entities.

Throughout this tutorial, you have learned how to perform basic operations with Core Data including creating, deleting, and retrieving. Hopefully this demonstration has helped you discover an alternative for data storage as opposed to using something like Firebase.

# See Also

[Apple's Core Data Documentation](https://developer.apple.com/documentation/coredata)

[In-Depth Core Data YouTube Tutorial](https://www.youtube.com/watch?v=O7u9nYWjvKk&t=2655s&ab_channel=CodeWithChris)