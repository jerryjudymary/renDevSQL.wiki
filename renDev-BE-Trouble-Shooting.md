# 1. 자체 TURN 서버 구축 ✔️


**`요구사항`**

WebRTC를 통한 영상통화 기능을 구현하기 위해, Peer to Peer 연결 및 중계 전송을 담당해줄 STUN/TURN 서버를 설정해야 합니다. STUN/TURN 서버 설정이 미흡하거나 설정한 서버가 제대로 동작하지 않는 경우 ICE candidate 교환에 실패하며 사용자간 mediaStream 교환이 이루어질 수 없습니다.

**`선택지`**

1안) 공개된 STUN/TURN 서버를 사용하기 (예: Google STUN 서버 등)

2안) 유료 TURN 서버 서비스를 활용하기 (예: [https://xirsys.com/](https://xirsys.com/))

3안) PeerJS 또는 Kurento, openVidu 등의 외부 기술을 도입하여 해결하기

**4안) 자체적으로 TURN 서버를 구성하여 관리하기 (채택)**

**`의견 조율`**

1. 공개 STUN/TURN 서버들은 연결 불안정성이 높으며, 특히 NAT을 이용하는 사용자가 거의 대다수이므로 반드시 TURN 서버를 활용하는 것이 좋은데 무료 TURN 서버는 찾기가 더욱 어려웠습니다(구글의 경우 STUN 서버는 유지하나 TURN 서버 지원이 종료된 것으로 파악됨). 
2. 유료 TURN 서버의 경우 가격이 저렴하지 않았으며, 프로젝트 기간 중 얼마나 많은 비용이 청구될지 가늠할 수 없어 제한된 예산에서 이 기능에 비용을 지출하는 것이 좋지 않다고 판단했습니다.
3. PeerJS나 Kurento를 사용하기 위해 해당 라이브러리 활용법을 새로 익히는 것은 효율적이지 않다 판단했으며, 특히 Kurento/openVidu는 대부분의 설정을 자동으로 구성해주는 대신에 세세한 기능의 구현에서 제약이 따를 것으로 판단했습니다.

**`의견 결정`**

coturn 라이브러리를 활용하면 매우 쉽게 EC2 인스턴스에 TURN 서버를 구축할 수 있음을 확인하고 이대로 구현하였으며, 안정적인 영상통화 기능의 구현이 이루어진 것으로 확인하였습니다.

***


# 2. 비즈니스 로직, 쿼리 수정으로 API 연산 복잡도, 코드 가독성 개선 ✔️

**`요구사항`**

기존의 프로젝트 전체 조회 - 상세 조회 로직에서 다수의 자식 테이블 레코드를 JOIN으로 가져오는 데이터를 가공하면서 map과 foreach등의 반복 배열 메서드가 중첩되어 수많은 요소를 분해 - 결합하며 가독성이 떨어지고, 요소가 늘어날 수록 시간- 공간 복잡도 체감이 예상되므로, 기존 sequelize 쿼리와 JS 로직을 재고하여 API 명세상 응답 구조의 변화 없이 복잡도 해결 요구.

<details>
    <summary>API 명세상 요구 응답 예시 보기</summary>

<details>
    <summary>- 프로젝트 전체 조회</summary>

  `      { "projects":`
        	`[`
        	 `{`
        			`"projectid": 36,`
        			`"nickname": "닉네임",`
        			`"title": "타이틀",`
        			`"subscript": "요약글",`
        			`"role": "backend",`
        			`"start": "2022-07-04",`
        			`"end": "2022-08-25",`
        			`"createdAt": "2022-07-09 11:23:56",`
        			`"skills": [`
        				`"React", "AWS", "JavaScript"`
        			`]`
        		`}`
        	 `…etc`
        	`]`
        `}`


</details>

    - 프로젝트 상세 조회 (3번의 JOIN 필요)
        
        ```jsx
        { "project":
        	{
        		"projectId": 46,
        		"id": 45,
        		"title": "프로젝트",
        		"details": "안녕하세요",
        		"role": "Backend",
        		"email": "jerryjudymary@gmail.com",
        		"start": "2022-12-15",
        		"end": "2022-12-30",
        		"subscript": "프로젝트입니다",
        		"createdAt": "2022-07-11 20:29:26",
        		"nickname": "jerry",
        		"skills": [
        			"Node.js",
        			"MySQL",
        			"Redis"
        			],
        		"photos": [
        				"https://..."
        			],
        		"applications": [
        			{
        				"id": null,
        				"status": "unmatched",
        				"resumeId": null,
        				"schedule": "2022-02-22 12:20:00",
        				"available": 0,
        				"applicationId": 196,
        				"interviewCode": null
        			},
        			{
        				"id": 62,
        				"status": "matched",
        				"resumeId": 191,
        				"schedule": "2022-02-23 12:40:00",
        				"available": 0,
        				"applicationId": 197,
        				"interviewCode": "9547d3"
        			}
        		]
        	}
        }
        ```

</details>


**`선택지`**

1안) 기존 시퀄라이즈 쿼리 메서드(raw, nest 등) 를 이용하여 반복문 최소화 - ORM 메서드 상 정밀한 가공의 어려움으로 2안(RAW QUERY) 선택 

**2안) MySQL RAW QUERY의 GROUPING과 서브쿼리 응용으로 데이터 SELECT 시점부터 가공되어 응답**

`**의견 조율**`

1. sequelize 도입 시점부터 고려해 온, 정밀한 쿼리 연산의 경우 RAW QUERY를 이용하자는 논의가 대두됨.
2. 응답으로 가공되어야 하는 객체를 매핑 - 분해 후 다시 재매핑하는 등의 연산 비용 낭비를 최소화하여야 함.
3. 페이지네이션을 고려한 커서 페이징 응답의 경우를 FE단에서 구현 전 미리 준비하여 추가 작성까지 완료하여야 함.

**`의견 결정`**

RAW QUERY를 이용해 쿼리 차원에서 데이터 가공 구조 결정이 가능할 것으로 판단, GROUP BY를 이용해 각 단계의 쿼리마다 그루핑을 진행함.

API Client 익스텐션을 이용해 스트레스 테스트 이전, 대략적으로 평균 200ms 에서 120 ms로의 조회 성능 개선을 확인함.

- 기존 seqeulize 쿼리 + Node.js 로직 보기
    - 프로젝트 전체 조회
        
        ```jsx
        const projectsQuery = await Project.findAll({
              include: {
                model: ProjectSkill,
                attributes: ["skill"],
                required: true, // 자식 테이블로 ProjectSkill row가 존재하는 projects만 불러옵니다
              },
            });
        
            if (!projectsQuery) {
              return res.status(404).json({ errorMessage: "프로젝트가 존재하지 않습니다." });
            }
        
            const projectSkills = projectsQuery.map((project) => project.ProjectSkills.map((skill) => skill["skill"]));
        
            let projects = [];
        
            projectsQuery.forEach((project, index) => {
              let createdAt = moment(project.createdAt).format("YYYY-MM-DD HH:mm:ss");
              let projectObject = {};
        
              projectObject.projectid = project.projectId;
              projectObject.nickname = project.nickname;
              projectObject.title = project.title;
              projectObject.subscript = project.subscript;
              projectObject.role = project.role;
              projectObject.start = project.start;
              projectObject.end = project.end;
              projectObject.createdAt = createdAt;
              projectObject.skills = projectSkills[index];
        
              projects.push(projectObject);
            });
         
            res.send({ projects: queryResult });
        ```
        
    - 프로젝트 상세 조회
        
        ```jsx
        const projectQuery = await Project.findOne({
        
              where: {
                projectId
              },
              include: [
                {
                  model: ProjectSkill,
                  attributes:['skill'],
                },
                {
                  model: ProjectPhoto,
                  attributes:['photo'],
                },
                {
                  model: Application,
                  attributes:['applicationId', 'schedule','available','status','interviewCode'],
                }
              ]
            });
        
            const skills = projectQuery.ProjectSkills.map(eachSkill => eachSkill.skill);
            const photos = projectQuery.ProjectPhotos.map(eachPhoto => eachPhoto.photo);
            const createdAt = moment(projectQuery.createdAt).format("YYYY-MM-DD HH:mm:ss");
        
            let applications = [];
        
            projectQuery.Applications.forEach((eachApp, index) => {
              let schedule = moment(eachApp.schedule).format("YYYY-MM-DD HH:mm:ss");
              let application = {};
        
              application.applicationId = eachApp.applicationId;
              application.schedule = schedule;
              application.available = eachApp.available;
              application.status = eachApp.status;
              application.interviewCode = eachApp.interviewCode;
        
              applications.push(application);
              }
            );
        
            const project = {
              projectId: projectQuery.projectId,
              id: projectQuery.id,
              title: projectQuery.title,
              details: projectQuery.details,
              role: projectQuery.role,
              email: projectQuery.email,
              start: projectQuery.start,
              end: projectQuery.end,
              subscript: projectQuery.subscript,
              nickname: projectQuery.nickname,
              createdAt,
              applications,
              photos,
              skills
            };
        ```
        
- 최종본 이전 시도한 기술적 접근 목록 보기
    1. GROUP_CONCAT으로 문자열을 배열 ‘형태’로 바꾸었으나,
    - (예시)
        
        ```jsx
        const query = `SELECT project.projectId, nickname, title, subscript, role, start, end, createdAt,
              CONCAT("[",GROUP_CONCAT(skill),"]") AS skills
              FROM project INNER JOIN project_skill
              ON project.projectId = project_skill.projectId
              GROUP BY project_skill.projectId`; 
            const queryResult = await sequelize.query(query, { type: QueryTypes.SELECT });
        ```
        
    
     이는 다시금 배열 객체로 형변환해야 하므로, 연산 낭비를 고려하여 결과적으로  JSON_ARRAYAGG와 JSON_OBJECT 등의 MySQL 쿼리 메서드 도입을 결정.
    
    1. 상세조회 시 JOIN 문을 나열하기만 한다면, 데카르트곱(카티전 곱) 현상이 발생할 것이므로 중복된 레코드를 포함하지 않는 다수의 JOIN - GROUP BY를 위해 2중 인라인 뷰 서브쿼리 작성 결정.

---

- **최종본 코드 + 주석 보기**
    - 프로젝트 전체 조회
        
        ```jsx
        const query = `SELECT project.projectId, nickname, title, subscript, role, start, end, createdAt,
          JSON_ARRAYAGG(skill) AS skills ${/* inner join으로 가져오고 쿼리 말미에 그룹화하는 project_skill 테이블의 skill을 skills라는 alias로 받아옵니다. */''}
          FROM project INNER JOIN project_skill
          ON project.projectId = project_skill.projectId
          GROUP BY project.projectId`;
        const projects = await sequelize.query(query, { type: QueryTypes.SELECT });
        ```
        
    - 프로젝트 전체 조회 (커서 페이징)
        
        ```jsx
        if (pageNumber === 0) {
              query = `
                SELECT mainQ.*, JSON_ARRAYAGG(skill) AS skills
                  FROM (
                    SELECT project.projectId, nickname, title, subscript, role, start, end, createdAt
                    FROM project
                    ORDER BY projectId DESC
                    LIMIT 2
                  ) mainQ
                INNER JOIN project_skill
                ON mainQ.projectId = project_skill.projectId
                GROUP BY mainQ.projectId
              `;
            } else {
              query = `
                SELECT mainQ.*, JSON_ARRAYAGG(skill) AS skills
                  FROM(
                    SELECT project.projectId, nickname, title, subscript, role, start, end, createdAt
                    FROM project
                    WHERE projectId < ${pageNumber}
                    ORDER BY projectId DESC
                    LIMIT 2
                  ) mainQ
                INNER JOIN project_skill
                ON mainQ.projectId = project_skill.projectId
                GROUP BY mainQ.projectId
              `;                          
            };
        
            res.send({ projects });
        ```
        
    - 프로젝트 상세 조회
        
        ```jsx
        const query = ` ${/* 이중 서브쿼리이므로 가운데부터 봐 주세요. */''}
              SELECT secondQ.*, JSON_ARRAYAGG(JSON_OBJECT( ${/* JSON_OBJECT만 쓰면 GROUP BY 메서드로 사용하지 못합니다 */''}
                'applicationId', applicationId,
                'resumeId', resumeId,
                'id', application.id,
                'available', available,
                'schedule', DATE_FORMAT(schedule,'%Y-%m-%d %H:%i:%S'),
                'status', status,
                'interviewCode', interviewCode
              )) AS applications
              FROM(
        
                SELECT mainQ.*, JSON_ARRAYAGG(photo) AS photos ${/* 이렇게 두 번째 join 부터 인라인 뷰 서브쿼리를 쓰는 이유는, */''}
                FROM( ${/* 단순히 나열하여 join할 경우 테이블의 결과값마다 서로 카티젼 곱이 되어 중복된 레코드를 출력하기 때문이죠! */''}
        
                  SELECT project.*,
                  JSON_ARRAYAGG(skill) AS skills
                  FROM project
        
                  INNER JOIN project_skill ${/* project_skill 테이블부터 join 후 그루핑 */''}
                  ON project.projectId = project_skill.projectId
        
                  WHERE project.projectId = '${projectId}'
                  GROUP BY project.projectId
        
                ) mainQ ${/* 인라인 뷰 서브쿼리의 경우 무조건 alias를 붙여 줘야 구문 오류가 생기지 않습니다 */''}
              
                LEFT JOIN project_photo ${/* photo의 경우 null 값도 존재하므로 LEFT JOIN 해 줍니다 */''}
                ON mainQ.projectId = project_photo.projectId
        
                GROUP BY mainQ.projectId
        
              ) secondQ
        
              INNER JOIN application
              ON secondQ.projectId = application.projectId
        
              GROUP BY secondQ.projectId
            `; 
        
            const project = await sequelize.query(query, { type: QueryTypes.SELECT });
        ```
        
- 개선 전후 응답 속도 보기 (API Client)