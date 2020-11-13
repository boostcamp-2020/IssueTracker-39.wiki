### Router

Express URL 매핑, Controller를 미들웨어로 호출

```javascript
const express = require('express');
const router = express.Router();
router.get('/list', issueController.getIssueList);

module.exports = router;
```

### Controller

Service 계층에서 필요한 Parameter 정의, 정제

Service 계층 호출

```javascript
const getIssueList = async (req, res, next) => {
  //if parameter required
  const {author, label, milestone, assignee, status} = req.body;

  const issueListResult = await issueService.getIssueList();
  res.json(issueListResult);
};
```

### Service

Business Logic을 실행하는 계층

Database 접근이 필요하면 Model계층을 호출

```javascript
const getIssueList = async () => {
  const {includeFilter, where} = createWhereFilterOption();

  try {
    const issueList = await issues.findAll();
    return issueList;
  } catch (e) {
    return;
  }
};
```

### Model

Service 계층의 요청에 따라 정해진 Query를 이용, Database에 접근하는 계층
