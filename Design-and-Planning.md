Be A Family

Design and Planning Document

22/10/29,

Version major.minor

## Document Revision History

Rev. 1.0 2022-10-29 - initial version

## Members

김수빈,  염준영,  최서린,  편진희

## System Architecture

![1.jpg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/23fe9339-83be-4f87-ac0c-7a9e70875d35/1.jpg)

Here is MVC of Be A Family.

![1.jpg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/23fe9339-83be-4f87-ac0c-7a9e70875d35/1.jpg)

There are 17 views and 5 models. 

### Model

Here is Entity-Relationship diagram for model design.

![2.jpg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/db8af6f5-f836-4ad4-908f-29a0834ebc07/2.jpg)

Rectangle stands for an entity set, ellipse stands for relationship between entities. Number next to line shows the cardinality constraints. Underlined attributes in entity sets are the primary key. 

The following is relation schema that shows the structure of Django models.

![3.jpg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/aa51f3fc-a051-4cee-8506-c6f3d426bc71/3.jpg)

Rectangle represents relation schema. Attributes and methods are listed inside relations. Underlined attribute represents primary key and foreign keys are indicated by arrow. Several methods can be added to a model during development process. 

### View

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ad12fd6c-9643-4bae-a1e1-e016fb4def73/Untitled.png)

1. Main page - Posts for Stray Animals (‘/’)
    - Show Posts for Stray Animals
    - There are three tabs, ‘개’, ‘고양이’, ‘기타’.
    - Each tab gets posts of said animals.
    - User can open filter component by clicking on ‘filter’ icon
    - In filter component, user can choose fields of ‘종’, ‘보호 기간’, and ‘나이/성별’. Clicking the ‘Search’ button inside the filter component renders specific posts matching the filter’s profile.
    - If the user clicks a post, navigate to Post detail page(2).
    - If the user clicks ‘+’ button :
        - If the user is logged-in, navigate to Create post page(3).
        - If the user isn’t logged-in, navigate to Log-in page(13).
2. Post detail page(‘/post/:id’)
    - Show the selected post and its details(pictures and other informations)
    - It has two buttons, ‘Like’ and ‘입양하기’.
    - Display ‘입양상담 진행중’ if the post’s writer is currently accepting applications.
    - If user clicks ‘Like’, save the state and display ‘Like’ button according to it.
    - If user clicks ‘입양하기’ :
        - If the user is logged-in, navigate to Submit application page(4).
        - If the user isn’t logged-in, navigate to Log-in page(13).
3. Create post page(‘/post/create’)
    - Create a post.
    - User inputs : Name, Animal, Species, Age, Sex, Neutralized, Additional Info, Pictures
    - If the user clicks ‘picture-upload’ button, change the photo preview to the photo that the user uploads.
    - If the user clicks ‘post’ button, create the post and increase ‘photo_id’
4. Submit application page(‘/post/:id/submit’)
    - User can write application and send it to post owner.
    - Two buttons, ‘설문 확인하기’ and ‘보내기’.
    - Show basic informations (pictures, title and time) of ‘/post:id/’.
    - User inputs : Name, Sex, Age, Phone Number, Available Time, Address, Married, Employment State, Check Survey(설문 확인하기)
    - If user agrees(checks) ‘Check Survey’, survey modal pops up.
    - Survey modal has two buttons, ‘완료’ and ‘취소’.
    - Clicking on ‘취소’ closes modal, ‘완료’ saves the user’s answers.
    - ‘보내기’ submits application to post owner.
5. My post/apply/reply page(‘/mypost/’)
    - Show : Posts I wrote/Posts I liked/Application status
    - If a post from ‘Posts I wrote’ is clicked, navigate to My post detail page(6).
    - If a post from ‘Posts I liked’, ‘Application status’ is clicked, navigated to that post’s detail page(2).
6. My post detail page(‘/mypost/:id/’)
    - Show: Layout and informations same as Post detail page(2).
    - Additional component of ‘입양 신청서 목록(List of applications)’.
    - 입양 신청서 목록 shows applications submitted by other users, made in Submit application page(4).
    - Clicking on an application displays a modal containing specific details.
7. My post edit page(‘/mypost/:id/edit/’)
    - Show input fields of Create post page(3). Fields are filled with previous post’s details.
    - If the user clicks ‘picture-upload’ button, upload new picture.
    - If the user clicks ‘picture-delete’ button, delete the picture.
    - If the user clicks ‘수정하기(edit)’ button, save the changed details. Navigate back to 5.
8. Adoption review list page(‘/review/’)
    - Show reviews of adopted animals.
    - Tabs and filter design : same as Main page(1).
    - If the user clicks a review, show ‘review detail modal’.
    - If the user clicks ‘+’ button :
        - If the user is logged-in, navigate to Create review modal page(9).
        - If the user isn’t logged-in, navigate to Log-in page(13).
9. Create review modal page(‘/review/create/’)
    - Create a review modal.
    - User inputs : Pictures, Additional Info
    - If the user clicks ‘picture-upload’ button, change the photo preview to the photo that the user uploads.
    - If the user clicks ‘post’ button, create the review and increase ‘review_id’. Navigate back to 8.
10. Q&A page(‘/qna/’)
    - Show two lists, FAQ and Q&As.
    - Clicking on a FAQ or Q&A post navigates to Q&A detail page(11).
    - If the user clicks ‘+’ button :
        - If the user is logged-in, navigate to Create Q&A page(12).
        - If the user isn’t logged-in, navigate to Log-in page(13).
11. Q&A detail page(‘/qna/:id’)
    - Show details of the Q&A.
    - Show comments.
    - Writing in the comment field & Clicking on ‘게시하기’ button adds the comment to comment list.
12. Create Q&A page(‘/qna/create/’)
    - Creates a new Q&A.
    - User inputs : A single field of Q&A.
    - Two buttons, ‘취소하기’ and ‘질문하기’.
    - Clicking on ‘취소하기’ discards any information written in Q&A field and navigate back to 10.
    - Clicking ‘질문하기’ submits user inputs and create a new Q&A. Increase ‘qna_id’.
13. Log-in page(‘/login/’)
    - Log in
    - Input : Id, Password
14. Sign-up page(‘/signup/’)
    - Sign up a new user
    - Get : Username, Id, Password, Confirm Password, Phone Number, Email and Address as user Inputs.
    - User can select an image to use as profile image.
15. My info page(‘/myinfo/’)
    - Shows personal information of the user.
    - User can change profile image by clicking ‘사진 업로드’.
    - User can edit personal information by clicking ‘회원정보 수정.’
    - ‘회원 탈퇴’ deletes user’s information permanently.


### Controller

![Controller.drawio (1).png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f7b9195b-edf4-4d59-baaf-761e70d9e38b/Controller.drawio_(1).png)

## Design Details

---

### Frontend Design

**Frontend Components**

![sss.jpg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b0cbff6a-303a-4a7b-9724-2b93161d2b06/sss.jpg)

**Frontend Algorithms**

1. main
    - onClickCreateButton(): Navigate to create post page.
2. layout
    - isLoggedIn(): Check if user is logged in.
3. header
    - onClickAdoptionProcessButton(): Navigate to adoption process info page.
    - onClickPostsButton(): Navigate to post list (=main) page.
    - onClickReviewsButton(): Navigate to review list page.
    - onClickQnaButton(): Navigate to qna list page.
    - onClickSidebarButton(): Sidebar menu is shown.
    - onClickDogButton(): Filter post list or review list to only those that has ‘animal_type: dog’.
    - onClickCatButton(): Filter post list or review list to only those that has ‘animal_type: cat’.
    - onClickEtcButton(): Filter post list or review list to except those that has ‘animal_type: cat’ or ‘animal_type: dog.
4. footer
    - onClickTermsButton(): Navigate to terms of service page.
    - onClickPrivacyPolicyButton(): Navigate to privacy policy page.
    - onClickAboutUsButton(): Navigate to notion page with description of our service.
5. sidebar
    - isLoggedIn(): Check if user is logged in. If user is logged in, logout button/myinfo button/ mypost button is shown. Else, login button/signup button is shown
    - onClickLoginButton(): Navigate to login page.
    - onClickLogoutButton(): Log out user.
    - onClickSignupButton(): Navigate to signup page.
    - onClickMyInfoButton(): Navigate to user info page.
    - onClickMyPostButton(): Navigate to user post page.
6. signUp
    - isLoggedIn(): Check if user is logged in.
    - onClickUploadButton(photo_path: string): Upload profile image. This image is saved when sign up is completed.
    - onClickSignUpButton(username: string, password: string): Create a new user. If username is already in use or username/password does not satisfy requirements, alert user to resubmit username/password. If sign up is successful, redirect to the login page.
7. login
    - isLoggedIn(): Check if user is logged in.
    - onClickLoginButton(username: string, password: string): Login user with given username and password. If (username, password) does not match with any user, alert user that login failed. If login is successful, redirect to the main page.
    - onClickSignUpButton(): Navigate to sign up page.
8. myInfo
    - isLoggedIn(): Check if user is logged in.
    - onClickUploadButton(user_photo_path: string): Re-upload profile image. This image is saved when edit is completed.
    - onClickEditButton(): Edit current user. If password input is changed, verify equality of password and password_check. If they don’t match, alert user that edit has failed. Else, send edit request. If edit is successful, alert user that edit is completed.
    - onClickDeleteButton(): Delete current user. If deleting user is successful, redirect to main page and user is automatically logged out.
9. post
    - onClickButton(post_id: number): Navigate to corresponding post detail page.
10. postCreate
    - isLoggedIn(): Check if user is logged in.
    - onClickUploadButton(photo_paths: string[]): Upload animal images. This image is saved when create post is completed.
    - onClickCreateButton(): Create post with given form data. Alert user when required fields are empty. If create is successful, redirect to corresponding post detail page.
11. postApply
    - isLoggedIn(): Check if user is logged in.
    - onClickCheckButton():
    - onClickSendButton(): Send application with given input data to the author of the post. Alert user when required fields are empty. If send is successful, redirect to the post detail page.
12. postEdit
    - isLoggedIn(): Check if user is logged in.
    - onClickUploadButton(): Re-upload animal images. This image is saved when edit post is completed.
    - onClickDeleteButton(): Delete the post. Redirect to main page.
    - onClickEditButton(): Edit the post. Alert user when required fields are empty. If edit is successful, redirect to post detail page.
13. postHeader
    - onClickApplyButton(): Navigate to corresponding post apply page.
    - onClickLikeButton(): Toggle like/unlike of user to the post.
14. postDetail
    - isLoggedIn(): Check if user is logged in.
    - onClickDeleteButton(): Delete the post. Redirect to main page.
    - onClickEditButton(): Redirect to corresponding post edit page.
15. applicationList
16. application
    - isLoggedIn(): Check if user is logged in.
    - onClickButton(): Show corresponding application modal.
17. applicationDetail
    - isLoggedIn(): Check if user is logged in.
    - onClickAcceptButton(): Send accept reply to the author of application.
    - onClickRejectButton(): Send reject reply to the author of application.
18. reviewList
    - onClickCreateButton():  Navigate to create review page.
19. review
    - onClickButton(): Show corresponding review modal.
20. reviewModal
    - onClickPrevButton(): Show previous photo on the modal. If current photo is the first, nothing happens.
    - onClickNextButton(): Show next photo on the modal. If current photo is the last, nothing happens.
    - onClickCancelButton(): Close review modal. Then, review list page is shown.
21. reviewCreate
    - isLoggedIn(): Check if user is logged in.
    - onClickUploadButton(): Upload animal images. This image is saved when create review is completed.
    - onClickPostButton(): Create review with given form data. Alert user when required fields are empty. If create is successful, redirect to corresponding review detail page.
22. qnaList
    - onClickCreateButton(): Navigate to create qna page.
23. qna
    - onClickButton(): Navigate to corresponding qna detail page.
24. qnaDetail
    - onClickSubmitButton(): Submit comment. If comment input is empty, alert user. If submit is successful, the comment is shown in the page.
25. qnaCreate
    - isLoggedIn(): Check if user is logged in.
    - onClickCancelButton(): Navigate back to qna list page. If qna create input is non-empty, ask for user to confirm canceling qna create.
    - onClickCreateButton(): Create qna with given input data. Alert user when required fields are empty. If create is successful, redirect to corresponding qna detail page.
26. qnaComment
    - isLoggedIn(): Check if user is logged in.

**Frontend Relations**

Here are relations between components. We represent aggregation and composition relations using UML notations. Normal arrow shows the transition. 

![pl.jpg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/88a0e2a2-48bb-4802-89be-da00e4cad4b7/pl.jpg)

### Backend Design

## Implementation Plan

---

## Testing Plan

---

### Unit testing

Every component and module should be tested. In each sprint, we would test implemented modules with following frameworks. We aim to achieve the code coverage over 90%. 

- Django: Python unit test
- React: React testing library

### Functional testing

Each API should be tested. We will create mock data for models, including users, posts, reviews, q&a. Also, we plan to upload photos of various sizes and ratio to check adequate display. The course of functional testing will align with overall course of the project. 

- Django: Python unit test
- React: React testing library

### Acceptance & integration testing

For integration testing, we will use Travis CI.


