# Guidelines for sending Merge Requests

To ensure that your Merge Requests are reviewed and accepted in a reasonable amount of time, please follow these guidelines so that the number of changes requested are minimised and acceptance can be faster

## Working on the Right Branches
You need to ensure that you are working on the right branch, and send the MR against the correct branch. If you are working on a bugfix that needs to go into master, then make sure you checkout the master branch, commit the fix, and push the change to the master branch of your fork. Then send the MR against the master branch.

Similarly, if you are working on a new feature or task that warrants it's own branch (this should be pre-decided between you and the Product Owner) make sure the work gets committed on that branch, and you send the MR on the new branch. 

## Title and description
Please ensure you include the Bug #, Feature # or Task # in the title. This ensures that the code can be understood better. 
Examples of a good Title
- Fixes Bug #2222 
- Feature #3333 Implement Adobe Connect as Lesson Type
- Task #4444 Add router for Courses
-  Bug #71524 Bug #78183 Bug #73835 Bug #78881 Bug #79898 

Examples of a bad title
- multiple_course_certificate_hackathon
- form validation 1
- Enrolled courses

The description should have a brief note about the implementation and any notes for the Product Owner. Merge Requests without a Bug, Task or Feature ID in the title will be closed without merging. 

Specifically for Merge Requests for *mobile app* projects, also add the link to the relevant API merge request in the comments section for the app merge request, and vice versa. 

## Coding Guidelines
- All code submitted in the MRs should by valid PHPCS code that passes the Joomla PHPCS validation. 
- You should limit the number of files that are changed in a single merge request to 10. If there are more than 10 files it becomes hard to review the changes, and your MR will get pushed back in the review queue. Such merge requests might also be rejected if there are too may changes in a single MR

## Working on Features
If you are specifically working on features, the PMS feature should have a Architecture / Design sign off from the Product Owner in the form of a comment in the PMS for that issue.

# Guidelines for Product Owners to Accept MRs

## Use Comments
- Make sure you use plenty use of the inline as well as overall comments to request changes. Remember, your goal is to make the product better and ensure the product platform becomes robust.
- If any MR should not be merged as it is, apply the label 'needs-improvement' so that people know that it's not ready for merging yet.

## Time to Accept
- You should ideally review the MR on the same day it was sent. The longer it takes for a MR to be reviewed and commented upon, the less likelihood of getting a fix in time. This could happen due to various reasons like unavailability of the developer or the developer losing the connect with the code that was developed.

## Promote smaller, task centric MRs
One of the key reasons a MR is not accepted in time is the amount of changes. If a single MR has too many changes to review it could be hard to figure out the impact of the changes. As a Product Owner you should promote smaller MRs that can be reviewed and merged faster.


# Bonus
Tag your Merge Requests with the #sbys tag to indicate that you have improved the code by removing code rather than adding !