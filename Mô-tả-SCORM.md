Scorm packages
zipped archive
imsmanifest.xml
Manifest structure (sơ sơ)
<manifest>
<matadata>: chỗ này chứa các thông tin liên quan đến schema
<lom:lom>: Lesson Object Metadata, chứa các thông tin liên quan đến khóa học: title, description,... @see http://scorm.com/scorm-explained/technical-scorm/content-packaging/metadata-structure/#
<organizations [default]>: thường chỉ có một default organization. Mục đích của thằng này là muốn present cùng một nội dung cho nhóm người học khác nhau thì cấu trúc bài học khác nhau
<organization [identifier] > : tương ứng với một section của khóa học
<title>
<item [identifier] [identifierref]>: một bài học / activity, có thể chứa các item con. identifierref trỏ đến resource tương ứng
<resources>
<resource identifier type="webcontent" href>
<metadata>: chứa lom giống ở trên
<file href>
<dependency identifierref>
<imsss:sequencingCollection>: chỗ này quy định trình tự và điều kiện các activity
<sequencing> (bổ sung sau)
More resources
http://scorm.com/scorm-explained/technical-scorm/content-packaging/manifest-structure/
http://scorm.com/scorm-explained/technical-scorm/content-packaging/
SCORM API
Khi play 1 package scorm, script trong package (SCO), thường là API wrapper được cung cấp sẵn sẽ tìm API trong global scope của cửa sổ cha. Tên của API được quy định là API với SCORM 11 hoặc SCORM 12, là API_1484_11 với SCORM 2004
• The LMS must launch the SCO in a browser window that is a child window or a child frame of the LMS window that contains the API Adapter.
• The API Adapter must be provided by the LMS.
• The only supported mechanism for API interaction from SCOs is through ECMAScript (JavaScript) calls.
• The API Adapter must be accessible via the DOM as an object named “API” or "API_1484_11"

API interface
SCORM 2004
declare module "Scorm2004" {
  interface API_1484_11 {
    Initialize(a: string | null) : boolean
    Terminate(a: string | null ) : boolean
    GetValue( element : CMIElement ) : string
    SetValue( element : CMIElement, value : string) : string
    Commit(a: string | null) : boolean
    GetLastError() : CMIErrorCode
    GetErrorString( errorCode : CMIErrorCode ) : string
    GetDiagnostic( errorCode : CMIErrorCode ) : string
  }


  type CMIElement = 'cmi._version' | // (characterstring, RO) Represents the version of the data model
    'cmi.comments_from_learner._children' | //(comment,location,timestamp, RO) Listing of supported data model elements
    'cmi.comments_from_learner._count' | // (non-negative integer, RO) Current number of learner comments
    'cmi.comments_from_learner.n.comment' |// (localized_string_type (SPM: 4000), RW) Textual input
    'cmi.comments_from_learner.n.location' // (characterstring (SPM: 250), RW) Point in the SCO to which the comment applies
    // and more

  enum CMIErrorCode {
    NoError = 0,
    GeneralException = 101,
    GeneralInitializationFailure = 102,
    GeneralArgumentError = 201,
    // and more, @see http://scorm.com/scorm-explained/technical-scorm/run-time/run-time-reference/
  }
}
SCORM 12
Scorm 11 và 12 có signature giống nhau
declare module "Scorm12" {

  interface API {
    LMSInitialize(a?: string | null): boolean
    LMSFinish(a?: string | null): boolean
    LMSGetValue(element: CMIElement ) : string
    LMSSetValue(element: CMIElement, value : string) : string
    LMSCommit(a: string | null) : boolean
    LMSGetLastError() : CMIErrorCode
    LMSGetErrorString(errorCode : CMIErrorCode) : string
    LMSGetDiagnostic(errorCode : CMIErrorCode) : string
  }

  type CMIElement = 'cmi.core._children' |
    'cmi.core.student_id' |
    'cmi.core.student_name' |
    'cmi.core.lesson_location' |
    'cmi.core.credit' |
    'cmi.core.lesson_status' |
    'cmi.core.entry' |
    'cmi.core.exit' |
    'cmi.core.score._children' |
    'cmi.core.score.raw' |
    'cmi.core.total_time' |
    'cmi.core.session_time' |
    'cmi.suspend_data' |
    'cmi.launch_data'
    // and more

  enum CMIErrorCode {
    NoError = 0,
    GeneralException = 101,
    InvalidArgumentError = 201,

    // and more, @see http://scorm.com/scorm-explained/technical-scorm/run-time/run-time-reference/
  }

}
TincanAPI, or xAPI 
RESTful API dùng để trao đổi các Tincan Statement mô tả action của người dùng. Bên phía backend lưu giữ các statement này thành một LRS - Learning Record Store mô tả tiến trình học của người dùng. SCORM package khi được play sẽ gửi các statement này cho backend cũng như lấy về state hiện tại của người học. Client được gọi là LRP - learning record provider.
Tincan Statement
Là một json object, bao gồm các thông tin
<actor> <verb> <object> [result] [context]
Ví dụ
{
  "actor": {
    "name": "Sally Glider",
    "mbox": "mailto:sally@example.com"
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed",
    "display": {"en-US": "completed"}
  },
  "object": {
    "id": "http://example.com/activities/solo-hang-gliding",
    "definition": {
      "name": { "en-US": "Solo Hang Gliding" }
    }
  },
  "result": {
    "completion": true,
    "success": true,
    "score": {
      "scaled": .95 // in term of score, this can be: {min: 0, max: 10, raw: 8}
    }
  }
  "timestamp": ISODate,
  "stored": ISODate // timestamp when statement is stored
}
Bảng sau mô tả các thành phần của statement
Element	Explanation	Considerations
Actor	An identity of the person who did the thing. People often have multiple identities e.g. personal and work email, Twitter etc. Only one is assigned to the experience.	Who is the person that the experience is about? See Who Did It?
Is the actor a single person or a group?
Which identity is most appropriate to use in this context? Are there any privacy issues? Will you need to associate multiple identifiers used to track different experiences?
Verb	The action being done by the actor.	Work with your developer to choose the most appropriate verb identifier.
Will statements be displayed in multiple languages? If so, will verb translations be stored within statements or hosted elsewhere?
Object	The thing the actor is acting on. This is normally an activity, but can also be a person, group or even another statement.	What information do you need to capture about the activity itself?

How will you create the activity id and ensure it’s unique? See Get the activity id right
Result	The outcome of the experience e.g. success, completion, score etc.	What does ‘result’ look like in the context of the experience you are tracking? Does it fit with the concept of pass/fail and complete/incomplete or do you need to track different data points using extensions?
Context	The context of the experience, e.g. the larger learning activity this formed a part of, any other related activities, the instructor or team, the platform and language used in the experience.	What information about the context of the experience needs to be captured?
How does the concept of ‘attempts’ work in your learning solution? This may be represented within the context.
Authority	The person or group that asserts that the thing happened.
The authority is set by the Learning Record Store based on the security credentials used.	Authority allows you to mark the source of the data so you can make use of data from more and less reliable sources.
Consider how the authority of data will be represented in reporting and analytics.
Timestamp	When the experience happened; not necessarily when the data was stored.	Will you need to store tracking data offline to be sent later?
Attachments	Files attached can be attached to the statement e.g. evidence of a learning activity.	Attachments can be useful, but consider data storage and performance implications.

Danh sách các verb và activity đã được ADL định nghĩa: http://xapi.vocab.pub/datasets/adl/
Voided statement
Statement không thể được sửa hoặc xóa. Để đánh dấu một statement là không còn hợp lệ, sử dụng statement mới với verb là void. Statement void chỉ hợp lệ khi LRS cũng chứa statement bị void.
Void statement không thể bị void.
Ví dụ void statement
{
	"actor" : {
		"objectType": "Agent",
		"name" : "Example Admin",
		"mbox" : "mailto:admin@example.adlnet.gov"
	},
	"verb" : {
		"id":"http://adlnet.gov/expapi/verbs/voided",
		"display":{
			"en-US":"voided"
		}
	},
	"object" : {
		"objectType":"StatementRef",
		"id" : "e05aa883-acaf-40ad-bf54-02c8ce485fb0"
	}
}
CURD Method
Retrival
GET /statements
return single statement or multiple statements. Multiple statements được trình bày dưới dạng statement result
Tham số
Parameter	Type	Default	Description	Required
statementId	String	
Id of Statement to fetch	Optional
voidedStatementId	String	
Id of voided Statement to fetch. see Voided Statements	Optional
agent	Agent or Identified Group Object (JSON)	
Filter, only return Statements for which the specified Agent or Group is the Actor or Object of the Statement.
Agents or Identified Groups are equal when the same Inverse Functional Identifier is used in each Object compared and those Inverse Functional Identifiers have equal values.
For the purposes of this filter, Groups that have members which match the specified Agent based on their Inverse Functional Identifier as described above are considered a match


See agent/group Object definition for details.	Optional
verb	Verb id (IRI)	
Filter, only return Statements matching the specified Verb id.	Optional
activity	Activity id (IRI)	
Filter, only return Statements for which the Object of the Statement is an Activity with the specified id.	Optional
registration	UUID	
Filter, only return Statements matching the specified registration id. Note that although frequently a unique registration will be used for one Actor assigned to one Activity, this cannot be assumed. If only Statements for a certain Actor or Activity are required, those parameters also need to be specified.	Optional
related_activities	Boolean	false	Apply the Activity filter broadly. Include Statements for which the Object, any of the context Activities, or any of those properties in a contained SubStatement match the Activity parameter, instead of that parameter's normal behavior. Matching is defined in the same way it is for the "activity" parameter.	Optional
related_agents	Boolean	false	Apply the Agent filter broadly. Include Statements for which the Actor, Object, Authority, Instructor, Team, or any of these properties in a contained SubStatement match the Agent parameter, instead of that parameter's normal behavior. Matching is defined in the same way it is for the "agent" parameter.	Optional
since	Timestamp	
Only Statements stored since the specified Timestamp (exclusive) are returned.	Optional
until	Timestamp	
Only Statements stored at or before the specified Timestamp are returned.	Optional
limit	Nonnegative Integer	0	Maximum number of Statements to return. 0 indicates return the maximum the server will allow.	Optional
format	String: (ids, exact, or canonical)	exact	If ids, only include minimum information necessary in Agent, Activity, Verb and Group Objects to identify them. For Anonymous Groups this means including the minimum information needed to identify each member. 

If exact, return Agent, Activity, Verb and Group Objects populated exactly as they were when the Statement was received. An LRS requesting Statements for the purpose of importing them would use a format of "exact" in order to maintain Statement Immutability. 

If canonical, return Activity Objects and Verbs populated with the canonical definition of the Activity Objects and Display of the Verbs as determined by the LRS, after applying the language filtering process defined below, and return the original Agent and Group Objects as in "exact" mode.	Optional
attachments	Boolean	false	If true, the LRS uses the multipart response format and includes all attachments as described previously. If false, the LRS sends the prescribed response with Content-Type application/json and does not send attachment data.	Optional
ascending	Boolean	false	If true, return results in ascending order of stored time	Optional
StatementResult
IStatementRestult {
  statements: IStatement[]
  more: string // link đến trang sau
}
Create 
POST /statements
PUT /statements cũng có thể được dùng nhưng không được khuyến cáo
Return mảng các id của statement
Khi dữ liệu post lên có id và dữ liệu này không khớp với statement đã lưu, return 409 Conflict
Update
Không hỗ trợ. Xem voided statement.
Delete
Không hỗ trợ. Xem voided statement.
Authentication
Tincan API sử dụng OAuth hoặc Basic HTTP Authentication với (username, password)
OAuth enpoint
Name	Endpoint	Example
Temporary Credential Request	OAuth/initiate	http://example.com/xAPI/OAuth/initiate
Resource Owner Authorization	OAuth/authorize	http://example.com/xAPI/OAuth/authorize
Token Request	OAuth/token	http://example.com/xAPI/OAuth/token

More resources
https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#authentication
SCORM to Tincan API
Chuyển việc đọc / ghi SCORM data model thành gửi các Tincan statement
Ví dụ: (nguồn: https://github.com/adlnet/xAPI-SCORM-Profile/blob/master/xapi-scorm-profile.md#32-general-guidance-on-statements)
xAPI Verb	SCORM Equivalent	Description	Scope
initialized	Initialize()
LMSInitialize()	Initialization of the SCO attempt	SCO
terminated	Terminate()
LMSFinish()	Termination of the SCO attempt	SCO
suspended	cmi.exit=suspend
cmi.core.exit=suspend	Suspension of the SCO attempt	SCO
resumed	cmi.entry=resume
cmi.core.entry=resume	Resumption of the SCO attempt	SCO
passed	cmi.success_status=passed
cmi.core.lesson_status=passed	The leaner's performance on this attempt at least met the minimum threshold for the activity	course
SCO
objective
Tham khảo: 
https://github.com/adlnet/xAPI-SCORM-Profile/blob/master/xapi-scorm-profile.md
http://tincanapi.com/scorm-to-tin-can-api-cookbook/
