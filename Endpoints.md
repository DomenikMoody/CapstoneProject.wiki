# Endpoints

## Route: users()
The user_routes variable creates a Blueprint object named 'users'. The Blueprint helps organize related routes and views.
* URL: /
* HTTP Method: GET
* Description: This route fetches all users from the database and returns a JSON response containing a list of user dictionaries.
* Required Permissions: The user must be logged in (@login_required decorator).
* Returns: A JSON response containing a list of user dictionaries. Each user dictionary represents a user and contains user information.

## Route: user(id)
The user_routes variable creates a Blueprint object named 'users'. The Blueprint helps organize related routes and views.
* URL: /<int:id>
* HTTP Method: GET
* Description: This route retrieves a specific user from the database based on the provided id parameter and returns a JSON response containing the user's information.
* Parameters:
* id (integer): The unique identifier of the user.
* Required Permissions: The user must be logged in (@login_required decorator).
* Returns: A JSON response containing a dictionary representing the user and their information.

## Route: user_edit(id)
The user_routes variable creates a Blueprint object named 'users'. The Blueprint helps organize related routes and views.
* URL: /<int:id>/edit
* HTTP Method: PUT
* Description: This route allows the user to edit their profile information. The edited data is sent as a form submission and processed to update the user's information in the database.
* Parameters:
* id (integer): The unique identifier of the user.
* Required Permissions: The user must be logged in (@login_required decorator).
* Request Body: This route expects a form submission containing the following fields:
* profile_image: Optional. An image file representing the user's profile picture.
* username: Optional. The updated username for the user.
* first_name: Required. The updated first name for the user.
* last_name: Required. The updated last name for the user.
* bio: Required. The updated biography for the user.
* Returns:
* If the form submission is valid and the user's profile is successfully updated:
* A JSON response containing a dictionary representing the updated user and their information

## Route: get_all_comments()
The comment_routes variable creates a Blueprint object named 'comment'. The Blueprint helps organize related routes and views.
* URL: /
* HTTP Method: GET
* Description: This route fetches all comments from the database and returns a JSON response containing a list of comment dictionaries.
* Returns: A JSON response containing a list of comment dictionaries. Each comment dictionary represents a comment and contains comment information.

## Route: create_comment()
The comment_routes variable creates a Blueprint object named 'comment'. The Blueprint helps organize related routes and views.
* URL: /new
* HTTP Method: POST
* Description: This route allows the creation of a new comment. The comment data is sent as a form submission and processed to create a new comment in the database.
* Required Permissions: The user must be logged in (@login_required decorator).
* Request Body: This route expects a form submission containing the following fields:
* user_id (integer): The ID of the user creating the comment.
* video_id (integer): The ID of the video the comment belongs to.
* comment (string): The content of the comment.
* Returns:
* If the form submission is valid and the comment is successfully created:
* A redirection to the home page.
* If the form submission is invalid:
* A JSON response with a message indicating bad data.

## Route: edit_comment_by_id(id)
The comment_routes variable creates a Blueprint object named 'comment'. The Blueprint helps organize related routes and views.
* URL: /<int:id>
* HTTP Method: PUT
* Description: This route allows the user to edit a comment identified by the provided id parameter. The edited comment data is sent as a form submission and processed to update the comment's content in the database.
* Parameters:
* id (integer): The unique identifier of the comment.
* Request Body: This route expects a form submission containing the following fields:
* comment (string): The updated content of the comment.
* Returns:
* If the form submission is valid and the comment is successfully updated:
* A JSON response containing a dictionary representing the updated comment and its information.
* If the form submission is invalid:
* A string indicating bad data.

## Route: delete_comment_by_id(id)
The comment_routes variable creates a Blueprint object named 'comment'. The Blueprint helps organize related routes and views.
* URL: /<int:id>
* HTTP Method: DELETE
* Description: This route allows the user to delete a comment identified by the provided id parameter.
* Parameters:
* id (integer): The unique identifier of the comment.
* Required Permissions: The user must be logged in (@login_required decorator).
* Returns:
* A JSON response with a message indicating the successful deletion of the comment

## Route: get_all_playlists()
The playlist_routes variable creates a Blueprint object named 'playlist'. The Blueprint helps organize related routes and views.
* URL: /
* HTTP Method: GET
* Description: This route fetches all playlists from the database and returns a JSON response containing a list of playlist dictionaries.
* Returns: A JSON response containing a list of playlist dictionaries. Each playlist dictionary represents a playlist and contains playlist information.

## Route: get_playlist_by_id(id)
The playlist_routes variable creates a Blueprint object named 'playlist'. The Blueprint helps organize related routes and views.
* URL: /<int:id>
* HTTP Method: GET
* Description: This route fetches a playlist from the database based on the provided id parameter and returns a JSON response containing the playlist dictionary.
* Parameters:
* id (integer): The unique identifier of the playlist.
* Returns: A JSON response containing the playlist dictionary representing the playlist and its information.

## Route: create_playlist()
The playlist_routes variable creates a Blueprint object named 'playlist'. The Blueprint helps organize related routes and views.
* URL: /new
* HTTP Method: POST
* Description: This route allows the creation of a new playlist. The playlist data is sent as a form submission and processed to create a new playlist in the database.
* Required Permissions: The user must be logged in (@login_required decorator).
* Request Body: This route expects a form submission containing the necessary fields for creating a playlist.
* Returns:
* If the form submission is valid and the playlist is successfully created:
* A redirection to the home page.
* If the form submission is invalid:
* A JSON response with a message indicating bad data.

## Route: edit_playlist_by_id(id)
The playlist_routes variable creates a Blueprint object named 'playlist'. The Blueprint helps organize related routes and views.
* URL: /<int:id>
* HTTP Method: PUT
* Description: This route allows the user to edit an existing playlist identified by the provided id parameter. The updated playlist data is sent as a form submission and processed to update the playlist in the database.
* Request Body: This route expects a form submission containing the necessary fields for updating a playlist.
* Returns:
* If the form submission is valid and the playlist is successfully updated:
* A JSON response containing the updated playlist dictionary and its information.
* If the form submission is invalid:
* A string indicating bad data.

## Route: add_video_to_playlists()
The playlist_routes variable creates a Blueprint object named 'playlist'. The Blueprint helps organize related routes and views.
* URL: /add
* HTTP Method: PUT
* Description: This route allows the user to add a video to one or more playlists. The video and playlist information are sent as a form submission and processed to update the playlists in the database.
* Required Permissions: The user must be logged in (@login_required decorator).
* Request Body: This route expects a form submission containing the necessary fields for adding a video to playlists.
* Returns: A JSON response indicating the success or failure of the operation.

## Route: remove_video_from_playlist(playlist_id, video_id)
The playlist_routes variable creates a Blueprint object named 'playlist'. The Blueprint helps organize related routes and views.
* URL: /<int:playlist_id>/delete/<int:video_id>
* HTTP Method: DELETE
* Description: This route allows the user to remove a video from a playlist. The playlist and video are identified by the provided playlist_id and video_id parameters, respectively.
* Required Permissions: The user must be logged in (@login_required decorator).
* Parameters:
* playlist_id (integer): The unique identifier of the playlist.
* video_id (integer): The unique identifier of the video to be removed from the playlist.
* Returns: A JSON response with a message indicating the successful update of the playlist.

## Route: delete_playlist_by_id(id)
The playlist_routes variable creates a Blueprint object named 'playlist'. The Blueprint helps organize related routes and views.
* URL: /<int:id>
* HTTP Method: DELETE
* Description: This route allows the user to delete a playlist identified by the provided id parameter.
* Required Permissions: The user must be logged in (@login_required decorator).
* Parameters:
* id (integer): The unique identifier of the playlist.
* Returns: A JSON response with a message indicating the successful deletion of the playlist.

## Route: get_all_video()
The video_routes variable creates a Blueprint object named 'video'. The Blueprint helps organize related routes and views.
* URL: /
* HTTP Method: GET
* Description: This route fetches all videos from the database and returns a JSON response containing a list of video dictionaries.
* Returns: A JSON response containing a list of video dictionaries. Each video dictionary represents a video and contains video information.

## Route: get_video_by_id(id)
The video_routes variable creates a Blueprint object named 'video'. The Blueprint helps organize related routes and views.
* URL: /<int:id>
* HTTP Method: GET
* Description: This route fetches a video from the database based on the provided id parameter and returns a JSON response containing the video dictionary.
* Parameters:
* id (integer): The unique identifier of the video.
* Returns: A JSON response containing the video dictionary representing the video and its information.

## Route: create_video_by_id()
The video_routes variable creates a Blueprint object named 'video'. The Blueprint helps organize related routes and views.
* URL: /new
* HTTP Method: POST
* Description: This route allows the creation of a new video. The video data is sent as a form submission and processed to create a new video in the database.
* Required Permissions: The user must be logged in (@login_required decorator).
* Request Body: This route expects a form submission containing the necessary fields for creating a video.
* Returns:
* If the form submission is valid and the video is successfully created:
* A JSON response containing the newly created video dictionary and its information.
* If the form submission is invalid:
* A JSON response with an error indicating bad data.

## Route: edit_video_by_id(id)
The video_routes variable creates a Blueprint object named 'video'. The Blueprint helps organize related routes and views.
* URL: /<int:id>
* HTTP Method: PUT
* Description: This route allows the user to edit an existing video identified by the provided id parameter. The updated video data is sent as a form submission and processed to update the video in the database.
* Request Body: This route expects a form submission containing the necessary fields for updating a video.
* Returns:
* If the form submission is valid and the video is successfully updated:
* A JSON response containing the updated video dictionary and its information.
* If the form submission is invalid:
* A JSON response with an error indicating bad data.

## Route: delete_video_by_id(id)
The video_routes variable creates a Blueprint object named 'video'. The Blueprint helps organize related routes and views.
* URL: /<int:id>
* HTTP Method: DELETE
* Description: This route allows the user to delete a video identified by the provided id parameter.
* Required Permissions: The user must be logged in (@login_required decorator).
* Parameters:
* id (integer): The unique identifier of the video.
* Returns: A JSON response with a message indicating the successful deletion of the video.

## Route: unlike_video_by_id(id, userId)
The video_routes variable creates a Blueprint object named 'video'. The Blueprint helps organize related routes and views.
* URL: /<int:id>/likes/users/<int:userId>
* HTTP Method: DELETE
* Description: This route allows the user to remove their like from a video. The video and user are identified by the provided id and userId parameters, respectively.
* Required Permissions: The user must be logged in (@login_required decorator).
* Parameters:
* id (integer): The unique identifier of the video.
* userId (integer): The unique identifier of the user.
* Returns: A JSON response with a message indicating the successful removal of the like.

## Route: like_video_by_id(id, userId)
The video_routes variable creates a Blueprint object named 'video'. The Blueprint helps organize related routes and views.
* URL: /<int:id>/likes/users/<int:userId>
* HTTP Method: POST
* Description: This route allows the user to like a video. The video and user are identified by the provided id and userId parameters, respectively.
* Required Permissions: The user must be logged in (@login_required decorator).
* Parameters:
* id (integer): The unique identifier of the video.
* userId (integer): The unique identifier of the user.
* Returns: A JSON response with a message indicating the successful like.
