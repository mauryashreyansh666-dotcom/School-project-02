# Firestore Database Design

## users/{uid}
- role: student | parent | teacher | admin
- name
- email
- phone
- photoUrl
- active
- createdAt
- updatedAt

## students/{studentId}
- userId
- admissionNo
- classId
- section
- rollNo
- parentIds[]
- photoUrl
- active

## classes/{classId}
- name
- section
- classTeacherId
- academicYear

## attendance/{recordId}
- studentId
- classId
- date
- status: present | absent | late | leave
- markedBy
- createdAt

## homework/{homeworkId}
- classId
- subject
- title
- description
- dueDate
- attachmentUrl
- createdBy
- createdAt

## fees/{feeId}
- studentId
- academicYear
- feeType
- amount
- dueDate
- status: pending | paid | partial
- paymentReference
- receiptUrl
- updatedAt

## notices/{noticeId}
- title
- body
- audience[]
- attachmentUrl
- publishedBy
- publishedAt
- pinned

## leaves/{leaveId}
- studentId
- fromDate
- toDate
- reason
- status: pending | approved | rejected
- reviewedBy
- reviewerComment
- createdAt

## results/{resultId}
- studentId
- exam
- subject
- marks
- maxMarks
- grade
- publishedAt

## timetable/{entryId}
- classId
- day
- period
- subject
- teacherId
- startTime
- endTime
- room

## messages/{messageId}
- senderId
- receiverId
- body
- attachmentUrl
- createdAt
- read

## settings/school
- schoolName
- logoUrl
- schoolPhotoUrl
- address
- phone
- email
- website
- tagline
- primaryColor

Use Firebase Security Rules so each role can only read/write permitted documents.
