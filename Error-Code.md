# ErrorResponse 형식
```
{
    status : 40401,
    errorCode : "CMT001",
    message : "존재하지 않는 댓글입니다.",
    detail : "commentId : 3"
}
```

# Error code

## Comment
| Error name | Error status | Error code | Message |
| --- | --- | --- | --- |
| COMMENT_NOT_FOUND             | 40401       | CMT001     | 존재하지 않는 댓글입니다.           |
| POST_NOT_EXISTS               | 40402       | CMT002     | 존재하지 않는 포스트입니다.         |
| MEMBER_NOT_EXISTS             | 40403       | CMT003     | 존재하지 않는 회원입니다            |
| PARENT_COMMENT_NOT_FOUND      | 40404       | CMT004     | 존재하지 않는 댓글에 대한 답글입니다. |
| FORBIDDEN_COMMENT_UPDATE      | 40301       | CMT005     | 댓글을 수정할 권한이 없습니다.      |
| FORBIDDEN_COMMENT_DELETE      | 40302       | CMT006     | 댓글을 삭제할 권한이 없습니다.      |
| INVALID_COMMENT_REQUEST_FORMAT| 40001       | CMT007     | 요청 형식이 잘못되었습니다.         |

## Coupon
| Error name | Error status | Error code | Message |
| --- | --- | --- | --- |

## Like
| Error name | Error status | Error code | Message |
| --- | --- | --- | --- |
| LIKE_NOT_EXISTS | 40401 | LIKE001 | 존재하지 않는 Like |
| DUPLICATE_LIKE_ATTEMPTION | 40001 | LIKE002 | 한 회원에 한 게시물에 대해 중복해서 좋아요를 남길 수 없습니다. |
| POST_OR_MEMBER_NOT_EXISTS | 40002 | LIKE003 | 해당 글 또는 회원이 존재하지 않습니다. |

## Matching
| Error name | Error status | Error code | Message |
| --- | --- | --- | --- |
| OUT_OF_LIMIT_MATCHING_REQUEST | 40001 | MAT001 | 매칭 신청 한도를 초과했습니다. |
| MATCHING_NOT_FOUND| 40401 | MAT002 | 매칭이 존재하지 않습니다. |

## Member
| Error name | Error status | Error code | Message |
| --- | --- | --- | --- |
| MEMBER_NOT_FOUND | 40401 | MB001 | memberId에 해당하는 회원이 없습니다 |
| MEMBER_CREATION_VALIDATION_ERROR | 40001 | MB002 | 회원 등록 에러 |
| FITNESS_LEVEL_UPDATE_NOT_ALLOWED | 40002 | MB003 | 운동 레벨 변경 거부 |
| MEMBER_ALREADY_EXISTS | 40003 | MB004 | 이미 존재하는 회원입니다 |

## Review
| Error name | Error status | Error code | Message |
| --- | --- | --- | --- |
| INVALID_EVALUATIONS | 40001 | RV001 | 리뷰 평가가 적합하지 않습니다. |
| REVIEW_BEFORE_MEETING | 40002 | RV002 | 미팅 성사 이전에 리뷰를 남길 수 없습니다 |
| ILLEGAL_MATCHING_STATE | 40003 | RV003 | 리뷰를 남길 수 있는 매칭 상태가 아닙니다 |
| DUPLICATE_REVIEW | 40004 | RV004 | 리뷰를 중복해서 올릴 수 없습니다 |

## Spec
| Error name | Error status | Error code | Message |
| --- | --- | --- | --- |

## Wish
| Error name | Error status | Error code | Message |
| --- | --- | --- | --- |
| FORBIDDEN_WISH_DELETE | 40301 | WISH001 | 찜을 삭제할 권한이 없습니다. |
| WISH_NOT_FOUND | 40401 | WISH002 | 존재하지 않는 찜입니다. |
| DUPLICATE_WISH | 40402 | WISH003 | 이미 존재하는 찜입니다. |

## Post
| Error name | Error status | Error code | Message |
| --- | --- | --- | --- |
| INVALID_REQUEST_FORMAT | 40001 | POST001 | 요청 형식이 잘못되었습니다. |
| POST_NOT_FOUND | 40401 | POST002 | 존재하지 않는 글입니다. |
| FORBIDDEN_UPDATE | 40301 | POST003 | 해당 게시글을 수정할 권한이 없습니다. |
| FORBIDDEN_DELETE | 40302 | POST004 | 해당 게시글을 삭제할 권한이 없습니다. |