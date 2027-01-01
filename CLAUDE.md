# דַּבֵּר

אפליקציה ללימוד אנגלית לדוברי עברית. ראו PROJECT_STATUS.md למצב העדכני.

## כללים
- מדברים עם יאיר רק בעברית.
- דַּבֵּר לא מתחבר לשום ממשק אחר (לא לאפליקציית הטיול): ריפו, Firebase ומפתחות משלו בלבד.
- יאיר עובד מאייפון בלבד: הדרכות צריכות להתאים לטלפון.

## צוות
- מוביל: הסשן הראשי (מדווח למשרד הסוכנים במסמך agents/daber-lead).
- ענבר, בודקת איכות (.claude/agents/inbar-qa.md): רצה לפני כל עדכון שמתפרסם.
  מדווחת למשרד הסוכנים במסמך agents/hired-daber-inbar.

## משרד הסוכנים (לוח סטטוס של יאיר)
artifact: 3d4269ba-0e00-44ce-bdf0-b2795c9bfbbb. לפני משימה קוראים את האוסף instructions (רלוונטי: project ריק או "דַּבֵּר (לימוד אנגלית)") ומסמנים seenBy.
כל בקשה של יאיר בצ'אט (שיש בה עבודה) נרשמת כמשימה. הקריאה הראשונה לכלי, לפני כל עבודה, היא db_write אחד עם שתי פעולות:
- set ל-tasks/c-<מזהה>: project "דַּבֵּר (לימוד אנגלית)", agentId, agentName, text (הבקשה בקצרה בעברית), source "chat",
  status "working", createdAt, updatedAt, steps [{at, text}], replies [].
- update ל-agents/<הסוכן>: status "working", statusSince, lastActivityAt, activity, job, stages [{text, state: done|now|next}].
בכל שלב אמיתי שמסתיים: מעדכנים steps, stages ו-updatedAt. מחכים ליאיר: משימה "waiting" עם question, סוכן "idle".
בסוף: משימה "done" (או "failed") עם result במשפט, סוכן "idle". המשך לאותו נושא = אותה משימה. שאלה קצרה בלי עבודה = בלי משימה.
זמנים ב-UTC אמיתי. בלי סיסמאות, מפתחות או פרטים אישיים בטקסט.
