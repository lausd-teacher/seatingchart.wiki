### Seating Chart
This is just the client-side on a seating chart app I have deployed to Schoology, a Learning Management System used in  my school district. 
When developing client side you may use any server side language you wish writing the expected json using a rest api.  

I want to keep the client sufficiently agnostic so that it may be implemented on other LMS platforms, namely Google Classroom. 

### **Objects**
For now the App's Objects are platform depended.
* [Course is based on Schoology - course section](https://developers.schoology.com/api-documentation/rest-api-v1/course-section);
* [Students is based on Schoology -enrollment ](https://developers.schoology.com/api-documentation/rest-api-v1/enrollment)
* [Teacher is based on Schoology - user](https://developers.schoology.com/api-documentation/rest-api-v1/user)
* [Groups is based on Schoology - gradingGroups](https://developers.schoology.com/api-documentation/rest-api-v1/grading-groups)


***
### **In house Objects**
class SeatingChart(){\
   let furniture[],\
   let procedures[],\
   let groups[],\
   let title:string,\
   let id:number,\
   let uid:string(platform specific),\
   let sectionId:string(platform specific),\
   let isDefault:boolean
}

class Furniture/Desks(){\
top:number\
left:number\
rotation:number\
seats[]: Seat{   position:number   student:string   }\
type:string(desk)\
kind:string(double, single)\
borderColor:string\
bgColor:string }

class Procedure(){\
sec:number (number of secs for transitions),\
instruction:string (instruction for students to follow) }

class Groups(){
 gradingGroups:SchoologyGradingGroup,\
color:string,\
title:string,
description:string }