# Pruebas unitarias del proyecto 🔧

_Para las pruebas se utilizó [**Jest**](https://jestjs.io/):_

### Pruebas de Reader:

```javascript
describe("Pruebas de Reader", () => {
    test("Json File", () => {
        const JsonFile = Reader.readJsonFile("./test/utils/test.json");

        expect(JsonFile[0]).toEqual({
            id: "6264d5d89f1df827eb84bb23",
            name: "Warren",
            email: "Todd@visualpartnership.xyz",
            credits: 508,
            enrollments: ["Visual Thinking Intermedio", "Visual Thinking Avanzado"],
            previousCourses: 1,
            haveCertification: true,
        });
    });
});
```

### Pruebas de EstudentsService:

```javascript
describe("Pruebas de EstudentsService", () => {
    test("1. Filtro de estudiantes por certificación", () => {
        const students = Reader.readJsonFile("./test/services/test.json");
        const haveCertification = EstudentsService.getHaveCertification(students);

        expect(haveCertification).toContain("Todd@visualpartnership.xyz");
    });
    test("2. Filtro de estudiantes por creditos", () => {
        const students = Reader.readJsonFile("./test/services/test.json");
        const haveCredits = EstudentsService.getCredits(students);

        expect(haveCredits[0].credits).toBeGreaterThanOrEqual(500);
    });
});

```

### Pruebas de StudentController:

```javascript
describe("Test de StudentController", () => {
    test("1. Estudiantes de Visual Partner-Ship", () => {
        const students = StudentController.getStudents();

        expect(students[0]).toEqual({
            id: "6264d5d89f1df827eb84bb23",
            name: "Warren",
            email: "Todd@visualpartnership.xyz",
            credits: 508,
            enrollments: ["Visual Thinking Intermedio", "Visual Thinking Avanzado"],
            previousCourses: 1,
            haveCertification: true,
        });
    });
    test("2. Estudiantes certificados", () => {
        const students = StudentController.getEmailsCertification();

        expect(students).toContain("Todd@visualpartnership.xyz");
    });
    test("3. Estudiantes con creditos mayores a 500", () => {
        const students = StudentController.getCredits();

        expect(students[8].credits).toBeGreaterThanOrEqual(500);
    });
});

```

>Las pruebas están disponibles en **GitHub Actions.**


