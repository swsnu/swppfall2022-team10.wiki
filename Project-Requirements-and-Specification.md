# Be a Family: Requirements and Specification Document

## Project Abstract
Every year, over 100,000 animals are abandoned by their owners. Unfortunately only 12 percent of these animals manage to find new homes. Over 40 percent are being euthanized in animal protection centers. On the other side, there are a lot of people with means and intent to adopt animals - but they undergo much difficulty whilst searching for the right one. Adoption processes also turn out to be long and cumbersome. So to reduce the level of difficulty in adoption processes while aiming to increase the overall adoption ratio, we suggest our service ‘Be A Family’. ‘Be A Family’ will be a web service for abandoned animal adoptions. In this website, users who find abandoned pets and foster them can post adoption notices freely for others to see. Users who wish to adopt an animal can search the website’s posts and contact the post-owners for further details. ‘Be A Family’ also provides useful tips on raising pets such as vaccination infos and eating habits for potential adopters. 
## Document Revision History
* Rev. 1.0 2022-10-09 - initial version

## Customer
For anyone who is interested in(or looking to adopt) abandoned animals.

## Competitive Landscape
### [Website for official national shelters](https://www.animal.go.kr/front/index.do)
* User experience: poor
### Websites for private animal shelters 
* Cannot view stray animals from official shelters such as [동물보호관리시스템 (animal.go.kr)](https://www.animal.go.kr/front/index.do) 
* Users can’t upload personal posts in case they decide to post a stray animal. 
* Adoption format differs from site to site.
### Paw In Hand:  Main platform for adopting strays. 
* Doesn’t support Web. 
* For web, user experience is enhanced in ways such as: 
Easy to search/share , provides larger screen, accessible across platforms, greater reach capability

## User Stories
### Feature: Login
#### Actors: User who intends to write posts/comments or send adoption application
#### Precondition: The user has to be a registered user
#### Trigger: User fills in appropriate id/password and clicks on the ‘로그인’ button
#### Scenario:
1. User is redirected to a page displayed with a form with id-input, pw-input and a login button, whenever login is required or the login button in the header is clicked.
2. After login, the user is redirected to the main view page.
#### Exceptions: 
1. The user does not fill out id/pw, or submit with wrong id/pw
#### Acceptance Test:
1. Given that the user has fill out id/pw fields
2. When the user clicks on the ‘로그인’ button
3. Then the user should be logged in and redirected to ‘Main View’ page

### Feature: Signup
#### Actors: User who intends to write posts/comments or send adoption application
#### Precondition: The user has to be a not-registered user
#### Trigger: User fills in required fields for signup and clicks on the ‘회원가입’ button
#### Scenario:
1. User clicks ‘회원가입’ button from header or ‘Login’ page. Then, the page displays multiple input fields required for signup.
2. After signup, the user is redirected to the ‘Login’ page.
#### Exceptions:
1. The user submits with id/pw not satisfying conditions or does not fill in required fields such as name, email, etc.
#### Acceptance Test:
1. Given that the user has fill out id/pw fields and other required fields
2. When the user clicks on the ‘회원가입’ button
3. Then the user should be signed up and redirected to ‘Login’ page

### Feature: Show user profile (detail)
#### Actors: User who intends to view his/her personal infos or change them
#### Precondition: The user has to be a registered user and logged in
#### Trigger: User clicks on the dropdown menu and clicks ‘내 회원정보’ button
#### Scenario:
1. The page displays profile image and various personal infos.
2. At the bottom ‘회원정보 수정’ button exists, when the user changes some infos and clicks the button, user info gets updated.
#### Exceptions:
1. During change, the user does not fill in necessary fields.
#### Acceptance Test:
1. When the user clicks on the ‘내 회원정보’ button in dropdown menu
2. Then the user should be able to view his/her user infos and change them.

### Feature: Posts for strayed animals (Main View)
#### Actors: User who wants to view/search/post articles of stray animals
#### Precondition: None. This is the main landing page. 
#### Trigger: User clicks ‘입양게시글’ on header
#### Scenario:
1. The page displays articles of stray animals. 
2. It also offers filter options-(dogs/cats/etc, age, sex, status) to aid user’s search. 
3. At the bottom “create post” button exists, which redirects to ‘Create Post’ Page. 
#### Exceptions: 
1. When a non-logged in user clicks the ‘create post’ button. 
#### Acceptance Test:
1. When a user enters the main page, then it should show posted articles.
2. If a non-logged in user clicks the ‘create post’ button, then redirect the user to the login page.
3. Search filter should show correctly filtered articles.

### Feature: Adoption Reviews
#### Actors: User who wants to view/search/post reviews of adoptions. 
#### Precondition: None. 
#### Trigger: User clicks ‘입양후기’ on header
#### Scenario:
1. The page displays articles of stray animal adoption reviews. 
2. It also offers filter options-(dogs/cats/etc) to aid user’s search.
3. At the bottom “create post” button exists, which redirects to ‘Create Review Post’ Page. 
#### Exceptions: 
1. When a non-logged-in user clicks the ‘create post’ button
#### Acceptance Test:
1. When a user click ‘입양 후기’ button on top bar, then it should show posted reviews.
2. If a non-logged in user clicks the ‘create post’ button, then redirect the user to the login page.
3. Search filter should show correctly filtered articles.

### Feature: Adoption Review Modal
#### Actors: User who wants to see details of specific adoption review post
#### Precondition: None
#### Trigger: User clicks on a post from ‘입양 후기’ Page
#### Scenario:
1. User clicks on a post from the ‘입양 후기’ Page. 
2. The modal containing details of the post pops up on screen.
3. Details include pictures of the adopted animal and written review contents. 
4. Modal disappears when the user clicks an area outside of modal.
#### Exceptions: None
#### Acceptance Test:
1. If a user clicks a post on ‘입양 후기’ page, then pop up appears. It should show details of the clicked review post.
2. It disappears when the user clicks outside of the popup window.

### Feature: My Posts/Apply/Reply 
#### Actors: User who wants to see his/her posts, applications and replies
#### Precondition: The user has to be a registered user and logged-in
#### Trigger: User clicks on the dropdown menu and clicks the ‘My Posts’ button
#### Scenario:
1. The page displays past posts/applications written by the user, along with reply forms answering to the user's animal posts. 
2. Post/Application/Reply detail pages are navigated when user clicks on a specific item
#### Exceptions: None
#### Acceptance Test:
1. If the user clicks the 'My Posts’ button on the dropdown menu, then it should redirect to the ‘My Posts’ page, which shows the user’s own post.
2. When a user clicks a specific post, then it redirects to a detailed page.

### Feature: Submit request form 
#### Actors: User who wants to adopt posted animals
#### Precondition: The user has to be a registered user and logged-in
#### Trigger: User clicks ‘입양 신청’ button on a post detail page
#### Scenario: 
1. User reads the announcement and terms for adoption, then clicks the ‘동의’ button.
2. Users fill in all required fields and submit the survey.
3. Click ‘보내기’ Button
#### Exceptions: 
1. User don’t agree terms
2. User don’t fill required fields
#### Acceptance Test:
1. If the user is not logged in, then redirect to the login page.
2. If the user is logged in, then show an announcement.
3. Redirect to writing request page only if user agrees with term.
4. Send a request form only if the user fills all required fields.

### Feature: Post detail
#### Actors: User who wants to see details of a specific post
#### Precondition: None
#### Trigger: Click the post(thumbnail) in the main page
#### Scenario: 
1. The detail post page is displayed.
#### Exceptions: None
#### Acceptance Test:
1. Click a specific post.
2. Check that the page is navigated to the correct detail page.

### Feature: Create Post
#### Actors: User who wants to write a new adoption post
#### Precondition: User has to be a registered user and logged in
#### Trigger: User clicks on the “Create post” button in the strayed animal list page
#### Scenario: 
1. The page displays a form for creating an adoption notice.
2. Users can find input fields such as ‘name’, ‘animal species’, ‘age’ etc. 
#### Exceptions: 
1. The user does not fill out any mandatory fields. 
#### Acceptance Test:
1. Given the user has fill out all the mandatory fields to post the adoption  notice
2. When the user click on the ‘게시하기’ button
3. Then ‘Create post page’ should be transferred to the “Post Detail” page that shows the adoption notice newly created by the user and the post that the user creates should be added to the strayed animal list page.

### Feature: Edit Post
#### Actors: User who posted the adoption notice
#### Precondition: User has to be a registered user and logged in and must have posted one or more the adoption notice
#### Trigger: User who posted the notice clicks on the edit button above the  adoption notice
#### Scenario: 
1. The page displays the same form that the ‘Create Post’ page displays, but the content which the user wrote is filled so that user can edit original post easily
2. At the bottom, there is an ‘수정하기’ button to reflect changes of contents.
#### Exceptions:
1. The user does not fill out any mandatory fields. 
#### Acceptance Test:
1. Given the user has filled out all the mandatory fields to post the adoption  notice.
2. When the user click on the ‘수정하기’ button
3. Then ‘Edit post page’ should be transferred to the “Post Detail” page of the notice and the notice which the user has posted is modified.

### Feature: View FAQ and questions in Q&A board
#### Actors: User who wants to view/search/post Q&A posts
#### Precondition: None
#### Trigger: User click on the ‘Q&A’ button
#### Scenario: 
1. There is a FAQ section which shows the frequently asked questions on top of the page.
2. Below the FAQ section, there is a Q & A section which shows the list of questions all users ask with ‘question name’, ‘question number’, ‘number of views’ etc.
3. Users can click each question to see questions and its comments.
#### Exceptions: None
#### Acceptance Test:
1. When the user click on the  ‘Q&A’ button
2. Then any page the user was watching should be transferred to the Q & A list page and this page should show a FAQ and Question list consisting of individual questions which many users have posted.

### Feature: Post a question to Q&A board
#### Actors: User who has any questions to ask
#### Precondition: User has to be a registered user and logged in
#### Trigger: User click on the ‘+’ button in Q&A Section
#### Scenario: 
1. There is an input field where users can write their questions. 
2. At the bottom, there are two buttons: 'cancel’ and ‘ask a question’. 
3. If a user wants to stop posting a question, then the user clicks ‘cancel’
4. If a user wants to post a question, then the user clicks the ‘ask a question’ button.
#### Exceptions: 
1. User has not logged in or user does not enter anything
#### Acceptance Test:
1. Given the user writes questions which the user want to ask
2. When the user click on the ‘질문하기’ button
3. Then ‘Create Q&A page’ should be transferred to the ‘Detail Question’ page that shows the question post newly created by the user, and the question post that the user creates should be added to the Q&A list page.
4. When the user click on the ‘취소하기’ button during writing the question
5. Then should return to the Q&A list page.

### Feature: View detail question and it’s comments 
#### Actors: User who wants to view Q&A post
#### Precondition: None
#### Trigger: User click on the specific question in Q&A list
#### Scenario: 
1. If a user wants to see specific questions and its comments, the user can click the question in the Q & A board. 
2. Then the page switches to the Detail Question page which shows the questions and its comments.
#### Exceptions: None
#### Acceptance Test:
1. When the user click on the  specific question on the Q&A list
2. Then the Q & A list page should be transferred to the Question Detail page of which the user clicked and the question, comments about that question should be shown to the user.

### Feature: Post comments to specific questions in Q&A board
#### Actors: User who intend to write comments to Q&A post
#### Precondition: User has to be a registered user and logged in
#### Trigger:  User click on the specific question in Q&A list
#### Scenario: 
1. In the Detail Question page, any logged-in user can post comments. 
2. At the bottom of the Detail Question page, there is an input field to write comments. 
#### Exceptions: 
1. User does not enter anything.
#### Acceptance Test:
1. Given the user writes comments about the question
2. When the user click on the ‘댓글 달기’ button
3. Then the user information, comment posted date and the comments should be added to the comment list.

### Feature: Create Review Post
#### Actors: User who wants to post an ‘Animal Review Post’ displayed in the Adoption Reviews page. 
#### Precondition: User has to be a registered user and logged in. Users should also have a record of adopting an animal from ‘Be A Family’. 
#### Trigger: User clicks on the “Create post” button in the Adoption Reviews page. 
#### Scenario: 
1. The page displays a form for creating an Adoption Review post. 
2. Input fields include ‘picture’ of the animal and contents(string). 
#### Exceptions: 
1. The user does not fill out any mandatory fields. 
#### Acceptance Test:
1. Given the user has fill out all the mandatory fields to post the adoption  notice.
2. When the user click on the ‘게시하기’ button
3. Then ‘Create Review Post’ should be transferred to the ‘입양후기’ page that shows the Adoption Review Post newly created by the user. The post that the user creates should be added to the Adoption Reviews page.

### Feature: Introduction to adoption procedure
#### Actors: A User who wants to learn details of adoption procedure.
#### Precondition: None
#### Trigger: Click ‘입양 절차 소개’ button on top bar.
#### Scenario: 
1. The user clicks ‘입양 절차 소개’ button on top bar.
2. The page on adoption procedure is displayed.
#### Exceptions: None
#### Acceptance Test:
1. When the user clicks ‘입양 절차 소개’ button, then check that correct page displays.

* Show user profile - Sprint 2
* Posts for strayed animals - Sprint 2
* My Posts/Apply/Reply - Sprint 2
* Submit request form - Sprint 2
* Post detail - Sprint 2
* Create Post - Sprint 2
* Edit Post - Sprint 2
* Adoption Reviews - Sprint 3
* Adoption Review Modal - Sprint 3
* Create Review Post - Sprint 3
* View FAQ and questions in Q&A board - Sprint 3
* Post a question to Q&A board - Sprint 3
* View detail question and its comments - Sprint 3
* Introduction to adoption procedure - Sprint 3
* Login - Sprint 4
* Signup - Sprint 4

## User Interface Requirements

[Figma link](https://www.figma.com/file/BeNbEuo7mr0OKYcS84cuwQ/BeAFamily)

* Login, Signup, Show user profile
<img width="5712" alt="Login" src="https://user-images.githubusercontent.com/54950413/195972815-709b8a1c-559a-44f1-8de6-a3e119d5cfe4.png">
* Posts for strayed animals, Submit request form, Create Post
<img width="5219" alt="Post" src="https://user-images.githubusercontent.com/54950413/195972823-6428419d-36c0-4e21-b636-5212a19e5bc5.png">

* My Posts/Apply/Reply, My Post View, Edit Post
<img width="5183" alt="MyPost" src="https://user-images.githubusercontent.com/54950413/195972827-4ecf394b-a11f-461a-905d-137b4b101aca.png">

* View FAQ and questions in Q&A board, View detail question and it’s comments, Post a question to Q&A board
<img width="6155" alt="QnA" src="https://user-images.githubusercontent.com/54950413/195972836-93d2a51e-7007-45d0-938d-93442af50e87.png">

* Adoption Reviews, Adoption Review Modal, Create Review Post
<img width="5778" alt="Review" src="https://user-images.githubusercontent.com/54950413/195972846-dc7b3310-7a98-4594-8062-7cfc7ad3649b.png">

* Introduction to adoption procedure
<img width="1768" alt="Announcement" src="https://user-images.githubusercontent.com/54950413/195972859-ba9bd8bd-6f97-42dd-8aa6-1c9b6ecf3d1d.png">

