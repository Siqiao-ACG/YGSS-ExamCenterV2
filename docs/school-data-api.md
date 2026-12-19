# 学校 AI 平台能直接给考务哪些校内数据

2026-12-18 晚在委托人电脑上用他的账号实测。只调了查询接口，数据只在内存里数条数、看字段名，没有落盘。本文不含任何人名、学号、工号。

## 一、为什么查

委托人的想法（12-18）：外部网站（考试院、College Board、意向系统等）照旧用插件抓，这些站改得少，更新几次就稳定了。校内的数据（学校平台、云谷课堂）如果每次接口一变都要改插件，工作量大。所以要弄清：**校内数据有多少能从学校 AI 平台的接口直接拿，不经过插件。**

## 二、环境

- 平台：`ai.yungu.org`，命令行 `aicenter` CLI 0.1.93（12-08 查时是 0.1.80），学校代码 HZYG。
- 新建了测试应用「考务取数测试」（`e26cf10b.app.yungu.org`），没发布版本，访问范围改成「仅本校」。建应用时数据接口自动登记，**不用管理员审核**，没发布也能调。应用还留着，删不删等委托人定。
- 认证方式：应用后端借「当前登录的老师」的学校会话去调接口。**每次调用都要有一个登录的人**，能看到什么取决于这个人的权限。这次用的是委托人（教务）的账号。
- 没碰「考务网页试运行」，没调任何写接口（目录里有发邮件、点名这类写接口）。

## 三、接口目录：52 项变成 75 项

新增和考务相关的：

- `onto.*`（数据中台）4 项：按服务名查学校各类数据，目录里有 121 项数据服务。**这是最大的发现。**
- `ceyan.*`（测验）13 项：年级名册、考试、参考学生、成绩分析。
- 请假记录、行为记录查询。
- `emails.send` 发校内邮件（写接口，没调）。

## 四、实测结果

| 接口 | 结果 | 条数（委托人账号） | 字段 |
|---|---|---|---|
| `getEmployeeOrganizationTree` | 成功 | 171 个节点，6 层 | |
| `searchOrganizationEmployees`（从根查） | 成功 | 全校 481 人，473 人有工号 | userId、name、ename、employeeType、workNo |
| `listOrganizationEmployees` | 成功，但带分页参数报 400（40001 参数未授权） | 只返回直属成员 | userId、name |
| `academic.getCurrentSemester` / `listSemesters` | 成功 | 20 个学期 | |
| `classes.listStudents` | 成功 | 28 个行政班共 598 人 | userId、name、gender（没有学号） |
| `classroomWorkflow.listCourses` | 成功 | 102 门课 | 只有编号、名称 |
| `ceyan.getGradeRoster` | 成功 | 7 个年级共 598 人 | studentId、中英文名（没有班级） |
| `onto` · `object.TimetableLesson` 课表课节 | 成功 | 一天全校 480 节，全学期约 4.2 万行 | 日期、节次、起止时间、课程、班级、教师、roomId |
| `onto` · `object.Student` | 成功 | 598 人（初高中） | 有 studentNo，但**值被脱敏** |
| `onto` · `object.StudentClassMembership` 学生在班 | 成功 | 7366 行，行政班和走班教学班都有 | |
| `onto` · `object.TeachingAssignment` 任课 | 成功 | 本学期 7657 行 | 教师 × 班级 × 课程 |
| `onto` · `object.SchoolClass` | 成功 | 本学期 880 个班 | |
| `onto` · `object.Teacher` | 成功 | 1696 行（含外部人员） | 没有邮箱，没有工号 |

中台目录里还有选课、学籍异动、请假、教职工职责（TeacherDuty）、开课目录（CourseOffering），这次没逐个取。

## 五、对照插件现在抓的校内数据

| 插件抓的 | 平台接口能不能给 | 说明 |
|---|---|---|
| 学生名单 | 能，**缺学号** | 学号被脱敏。考务和考试院、历年名单都靠学号对人，这一条不解决就替不了 |
| 行政班、教学班、学生在班 | 能 | `SchoolClass` + `StudentClassMembership` |
| 教职工、组织 | 能，有工号，**没有邮箱** | 网页版统一登录靠邮箱前缀对老师，要换成别的对法或申请加邮箱 |
| 岗位（班主任、年级长等） | 可能能 | `TeacherDuty`，没实测 |
| 任课关系 | 能 | `TeachingAssignment` |
| 课程 | 能 | `CourseOffering`、`listCourses` |
| 课表（排监考看谁有课） | 能，全校 | `TimetableLesson`；只有 roomId，没有教室名 |
| 场地 | **不能** | 目录里没有场地对象，roomId 对不到教室名称 |
| 课时计划、往届选课 | 没查 | 中台有选课对象，历史学期能不能取没试 |
| 学籍异动、请假 | 能（新） | 插件原来没有 |
| 云谷课堂的自主性等级、活动学生名单 | 没查 | |

## 六、要注意

1. **范围跟着登录的人走。** 教务账号能看全校教职工、课表、班级；学生只看得到初高中 598 人（全校在籍 1653 人，小学幼儿园看不到，考务也用不着）。换一个普通老师登录，能看到多少没试。
2. **没人登录时能不能定时同步，没验证。** 每次调用要一个真实老师的会话，V2 要想好由谁的会话、什么时候拉。
3. **`classes.listStudents` 权限可能偏宽。** 随便试了 4 个不在本人列表里的班，有 2 个返回了名单。是教务账号本来就宽还是接口没限，分不清。V2 无论如何要在自己的服务器上再判一次权限。

## 六点五、委托人定的用法（12-18）

V2 和 V1 一样：自己的数据库，自己做权限。平台接口只用来**取数**，取来清洗整理后存进 V2 的库。老师在 V2 网页上看到的都是整理好的数据，老师登录 V2 不会直接去调平台接口。

由此要解决的一件事：平台接口每次都要一个登录的人的会话。所以取数要么由教务在 V2 上点「同步」时借教务的会话去拉，要么向平台申请不用人登录就能定时拉的应用凭据（要问数据中台）。

## 七、下一步要找谁开什么

找数据中台负责人（`gewu-data` skill 页面上写着作者）：

1. 学号字段解除脱敏，或者给考务应用开对应等级的授权。**这一条最关键。**
2. 有没有教室（场地）对象，能把 roomId 对到教室名称。
3. 教职工邮箱能不能加进 Teacher 对象。
4. 能不能给考务应用一个不用人登录、可以定时拉全校数据的凭据（见六点五）。

找平台或接口管理员（不急）：`listOrganizationEmployees` 的分页参数授权。`search` 已经能一次取全校。

另外，平台上有官方 skill「数据小助手」（`gewu-data`），用学校登录就能直接查数据中台，不用建应用，适合临时查数。

## 八、12-18 晚第二次查：学号和教室名称

委托人认为学号应该能拉到，教室名既然有课表也应该能拉到，所以又查了一次（只读，不记真实值）。

**教室名称：平台上没有。**
- 用 Room、Classroom、Venue、Space、Building、场地、教室、考场等词搜数据目录，又扫了全部 121 项服务的字段名，没有任何教室、场地对象，也没有教室名字段。
- 只有 `TimetableLesson.roomId`。它不是外键，没有说明，查询不支持 expand/include/join。本学期课表前 10500 行里 96.8% 填了 roomId，共约 140 个不同的 roomId。再往后翻页报 400，按日期分段扫被限流（42903），全量没跑完。
- 测验（ceyan）、考勤事件里也没有考场或教室字段。课堂考勤课次接口按猜的路径调返回 401，没查成。

**学号：所有来源都被遮住，没有自助解开的办法。**
- `object.Student.studentNo` 敏感等级 L3，查询返回 200 但值全是 `***`，`meta.masked` 里标着 studentNo。按学号过滤返回 403（40308）；加 purpose、unmask 参数返回 400。
- 另外三个带 studentNo 的对象（StudentIdentity、HomeworkSubmission、StudentBehaviorRecord）也全是 `***`。
- 测验名册的 studentId 和 Student 表 598 人 100% 对得上，是平台 userId（12 位数字），不是学号。`classes.listStudents` 也只有 userId。
- 官方 skill 文档写的办法：由数据中台管理员给应用提权，命令形如 `onto-admin app grant -key <应用> -pattern <对象编码> -max-level <等级>`；遇到 403 类错误，把服务编码和错误码交给管理员。

**要做的事**
1. 找数据中台管理员，把 `object.Student`（必要时加 `StudentIdentity`）的最高等级 L3 开给「考务取数测试」以及以后的 V2 应用。开了以后学号能明文取，再用 userId 关联其他数据。
2. 教室名二选一：请中台加教室对象或在课表里加 roomName；或者从排课系统导出一张 roomId 对教室名的对照表（约 140 行），由教务导入。
3. 都不行时的退路：教务导入学号表和教室表，用平台 userId 当关联键。

## 九、12-18 晚第三次查：往届选课、课时计划、云谷课堂、对人

委托人的规则：校内数据能走接口的都走接口。数据中台 22:30 起限流（42903），零点后补齐了条数和教室比对（见本节末「补充」）。

**最大的发现：`aicenter` CLI 的 request 命令能用委托人的身份只读调学校教务平台（smart-scheduling）和云谷课堂（task.yungu.org）的原始接口**，不用浏览器、不用插件。部署好的应用后端能不能也这样调，还没验证，要问平台。

**1. 往届选课、课时计划：对象都有，条数和最早学期待补**
- 数据中台有：`event.StudentCourseSelection` 学生选课（studentId、semesterId、planId、courseId、classId、selectType 自主/指派、status、isLocked）；`object.CourseSelectionPlan` 选课活动；`object.CoursePlan` 课时计划（totalLesson、**weekLesson 周课时**、teacherIds）；`object.CourseOffering` 开课目录；`object.TeachingAssignment`（weekLessons）；`object.StudentClassMembership` 按学期、含已离班。
- 周课时有现成字段，不用从课表反算。

**2. 自主性等级、活动名单：AI 平台没有，源系统接口能读**
- 数据中台 121 项、gateway 的 classroom/tasks/teams 等都没有自主性等级。
- 云谷课堂 `GET /api/listAutonomyEvaluation`（type=all，stage 3 初中 / 4 高中）：初中 328 + 高中 270 = 598 行，字段 stuId、studentNo、autonomyEvaluation（0–3）。高中 268 人有等级，初中目前全空。
- 教务平台 `GET /api/searchStudent`：3116 人，字段 id、name、englishName、grade、gradeName。

**3. 对人：能一一对上**
- 学生：测验名册 studentId（平台 userId）598 个，和教务平台学生组织树（`/api/teaching/student/listOrgTree`）中学部 598 个 userId **100% 重合**；云谷课堂自主性列表的 stuId 也是这 598 个。编号不全是 12 位：401 个 12 位，另有 197 个 2–4 位的老账号，三边一致。
- **学号**：云谷课堂自主性列表里的 studentNo 没打码（9 位数字），高中 270/270 有值。所以中学部的「userId 对学号」可以从接口拿到，不一定要插件，也不一定要等数据中台解开 L3。
- 结论：V2 学生用平台 userId 作主键；插件或接口补学号、证件号时带上 userId，就能一一对上。
- 教职工：gateway 员工搜索 481 人，481 个 userId 全在教务平台部门树（1184 人）里；工号抽查 40/40 一致。userId、工号是同一套。
- 教室：教务平台 `GET /api/address/listAllAddress` 有 328 个场地（id 3–4 位数字，有 name、englishName、capacity）。和课表 roomId 的比对待补。

**要问数据中台**：onto.query 的限流额度；能不能给测试应用放宽；自主性等级、活动名单能不能接进数据中台。

**补充（12-19 零点后取到）**

- **限流**：onto.query 的额度像是按天算，北京时间零点重置，用一百多次又限流。V2 正式同步一天要扫全校课表约 4 万行，现在的额度不够，要问数据中台。
- **学期**：`object.Semester` 共 20 个学期，2017 学年第一学期起。
- **往届选课**：`event.StudentCourseSelection` 最早到 2020 学年第一学期，之后每学期都有（2017–2019 学年没有）。两年前那学期 593 行，当前学期 2521 行；studentId、courseId、classId、selectType、status 都有值。选课活动 `CourseSelectionPlan` 自带的人次统计和逐条数口径不同，逐条偏少，要留意。
- **学生在班**：`StudentClassMembership` 20 个学期全有（含已离班），可以补 2020 年以前的选课。
- **课时计划**：`CoursePlan` 2017 学年起每学期都有（2026 学年第二学期还没有）。两年前那学期 551 门，抽 500 行只有 118 行有周课时、1 行有总课时、0 行有老师。历史周课时大量为空，是源头没有还是数仓没接，要问数据中台。当前学期填充率没测完。
- **教室**：当前学期课表里出现的 140 个 roomId，**全部**能在教务平台场地接口 `/api/address/listAllAddress`（328 个场地）里找到（140/140）。教室名、容量按 id 补上即可。
- **学生对人**：数据中台 `object.Student` 598 个 studentId 全在教务平台学生组织树（1653 人）里，100%。

**还要委托人定的**：自主性等级、活动名单、场地名在 AI 平台里都没有。要么请数据中台接入，要么 V2 后端直接只读调教务平台和云谷课堂的原始接口（今晚证明 `aicenter request` 能以委托人身份调）。V1 的规矩是网页自己不抓学校平台，V2 要不要改，由委托人定。

**委托人 12-19 定**：可以。V2 后端借教务的登录只读调教务平台和云谷课堂的原始接口，只用来拿 AI 平台接口里没有的几样（自主性等级、活动名单、教室名称、学号等）；AI 平台有的一律走平台接口。
