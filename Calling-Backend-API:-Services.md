## HTTP Requests
To send / get data to / from backend, we will have to use HTTP requests. A request typically involves 
- A target URL to send the request to.
- A request method (see the [full list here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)) to indicate desired action. We will probably be using `GET` (retrieve data), `POST` (submit data), `PUT` (update data), `DELETE` (delete data).
    - If the method is `GET / DELETE`, we typically send a parameter (e.g., `user_id` to get or delete).
    - If the method is `POST / PUT`, we send a JSON object in the request body.
A request also involves headers, which pass additional information. We'll only be working with a few, which you'll see below.
## Setup
### HTTPClient
In `src/services/HttpClient.ts` there is a simple class to help with sending requests.
```typescript
import { authHeader } from "@/services/Auth.service";

class HttpClient {
  private static baseUrl: string = "http://localhost:5000";

  static async get(url: string, authRequired: boolean = false) {
    return fetch(`${this.baseUrl}${url}`, {
      headers: authRequired ? authHeader() : {},
    });
  }

  static async post(url: string, data: object, authRequired: boolean = false) {
    return fetch(`${this.baseUrl}${url}`, {
      method: "POST",
      body: JSON.stringify(data),
      headers: {
        "Content-Type": "application/json",
        ...(authRequired ? authHeader() : {}),
      },
    });
  }

  static async put(url: string, data: object, authRequired: boolean = false) {
    return fetch(`${this.baseUrl}${url}`, {
      method: "PUT",
      body: JSON.stringify(data),
      headers: {
        "Content-Type": "application/json",
        ...(authRequired ? authHeader() : {}),
      },
    });
  }

  static async delete(url: string, authRequired: boolean = false) {
    return fetch(`${this.baseUrl}${url}`, {
      method: "DELETE",
      headers: {
        ...(authRequired ? authHeader() : {}),
      },
    });
  }
}

export default HttpClient;
```
### Authentication
If the API requires the user to be logged in, we will have to pass the stored authentication token to the backend. By setting `authRequired` to be true when calling any of the methods, the following helper function will generate an object containing the token to add to the headers.
```typescript
/**
 * Get the authentication header to be used in API requests.
 * @returns an object with the Authorization header if the user is logged in, an empty object otherwise
 */
export function authHeader(): Record<string, string> {
  const token = getAuthToken();
  if (token) {
    return { Authorization: `Bearer ${token}` };
  } else {
    return {};
  }
}
```
## Endpoints
We also have a constants enum for storing the endpoints (`src/constants/endpoints.ts`) that looks like this
```typescript
export enum Endpoints {
  USERS = "/users",
  REGISTER = "/users/register",
  LOGIN = "/users/login",
  GET_CURRENT_USER = "/users/get_current_user",
  GET_USER_BY_ID = "/users/{user_id}",
  INTERNSHIP_BY_ID = "/internships/{internship_id}",
  GET_ALL_INTERNSHIPS = "/internships",
  CREATE_INTERNSHIP = "/internships/add_internship",
  GET_TIME_PERIODS = "/time_periods",
}
```
That way if we wanted to send a request using our HTTP client... we need merely run `HttpClient.get(Endpoints.get_time_periods)`, for example.
## Services
Typically, we will store the functionality / API calling logic in a separate file known as a service.
### Example: Login
In our OpenAPI docs, we have defined the login API as follows
```yaml
/users/login:
    post:
      summary: Log in a user
      tags:
        - User
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                username:
                  type: string
                password:
                  type: string
      responses:
        '200':
          description: User logged in successfully
        '401':
          description: Unauthorized - invalid credentials
```
This might not be the best example because we have not defined what the backend returns (since we are not good and do not update our OpenAPI), but at least we know what to send. May be more up to date to just check backend directly. The login method is
```python
@bp.route("/users/login", methods=["POST"])
def login() -> Response:
    """Generate a JWT token for the user."""
    try:
        username = request.json["username"]
        password = request.json["password"]
    except KeyError:
        response = {"message": "Invalid request"}
        return make_response(jsonify(response), 400)

    user = Users.query.filter_by(username=username).first()

    if user is None:
        response = {"message": "User not found"}
        return make_response(jsonify(response), 404)
    elif PasswordHasher.verify_password(password, user.password) is False:
        response = {"message": "Invalid password"}
        return make_response(jsonify(response), 401)

    access_token = create_access_token(identity=user.id)
    return jsonify(access_token=access_token)
```

In the User service (`src/services/User.service.ts`) we can thus write the login function accordingly.
```typescript
/**
 * Logs in a user.
 * @param userInfo the user login information
 * @returns the authentication token
 * @throws error if the username or password is invalid, or the login fails
 */
export async function loginUser(userInfo: UserLoginInfo) {
  const response = await HttpClient.post(Endpoints.LOGIN, userInfo);

  if (response.ok) {
    return response.json();
  }

  if (response.status === 401) {
    throw new Error("Invalid username or password");
  }

  throw new Error("Failed to log in");
}
```
Most endpoints will follow this format -- send a request to backend, check the response.