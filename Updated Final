
from drafter import *
from dataclasses import dataclass, field
import csv
import io
import math


# =====================================================
# DATA CLASSES
# =====================================================

@dataclass
class Assignment:
    name: str
    earned_points: float
    possible_points: float
    category: str


@dataclass
class GradeCategory:
    name: str
    weight: float
    drop_lowest: bool = False
    remaining_points: float = 0.0
    expected_score: float = 90.0


@dataclass
class Course:
    name: str
    categories: list[GradeCategory] = field(default_factory=list)
    assignments: list[Assignment] = field(default_factory=list)


@dataclass
class State:
    courses: list[Course] = field(default_factory=list)
    selected_course: int = 0
    target_grade: float = 85.0
    current_grade: float = 0.0
    page: str = "home"


# =====================================================
# HELPER FUNCTIONS
# =====================================================

def get_selected_course(state: State) -> Course:
    return state.courses[state.selected_course]


def notice(state: State, title: str,
           message: str, back_route: str) -> Page:
    return Page(state, [
        Header(title),
        message,
        Button("Back", back_route)
    ])


def category_weight_total(course: Course) -> float:
    total = 0.0

    for category in course.categories:
        total += category.weight

    return total


def weights_are_valid(course: Course) -> bool:
    return abs(category_weight_total(course) - 100.0) < 0.001


def category_choices(course: Course) -> list[str]:
    choices = []

    for i in range(len(course.categories)):
        choices.append(
            str(i) + ": " + course.categories[i].name
        )

    return choices


def read_choice_index(choice: str) -> int:
    return int(choice.split(":")[0])


def get_counted_points(
    course: Course,
    category: GradeCategory
) -> tuple[float, float]:

    matching = []

    for assignment in course.assignments:
        if assignment.category == category.name:
            matching.append(assignment)

    # Drop the lowest percentage if the category
    # is configured to drop one assignment.
    if category.drop_lowest and len(matching) >= 2:
        lowest = matching[0]

        for assignment in matching:
            current_percent = (
                assignment.earned_points
                / assignment.possible_points
            )

            lowest_percent = (
                lowest.earned_points
                / lowest.possible_points
            )

            if current_percent < lowest_percent:
                lowest = assignment

        matching.remove(lowest)

    earned = 0.0
    possible = 0.0

    for assignment in matching:
        earned += assignment.earned_points
        possible += assignment.possible_points

    return earned, possible


def calculate_category_average(
    course: Course,
    category: GradeCategory
):
    earned, possible = get_counted_points(course, category)

    if possible == 0:
        return None

    return earned / possible * 100


def calculate_current_grade(course: Course):
    weighted_total = 0.0
    active_weight = 0.0

    for category in course.categories:
        average = calculate_category_average(
            course, category
        )

        if average is not None and category.weight > 0:
            weighted_total += average * category.weight
            active_weight += category.weight

    if active_weight == 0:
        return None

    # Normalize across categories with entered grades.
    return weighted_total / active_weight


# =====================================================
# HOME PAGE
# =====================================================

@route
def index(state: State) -> Page:
    content = [
        Header("Grade Goal Calculator"),
        "Track assignments, calculate weighted grades, "
        "and plan the scores you need.",
        Button("Add a Course", "new_course_page")
    ]

    if len(state.courses) == 0:
        content.append("You have not added any courses yet.")

    else:
        options = []

        for i in range(len(state.courses)):
            options.append(
                str(i) + ": " + state.courses[i].name
            )

        content.extend([
            Header("Your Courses", 2),
            "Choose a course:",
            SelectBox(
                "course_choice",
                options,
                options[state.selected_course]
            ),
            Button("Open Course", "select_course")
        ])

    content.append(
        Button("Reset All Data", "confirm_reset_page")
    )

    return Page(state, content)


@route
def confirm_reset_page(state: State) -> Page:
    return Page(state, [
        Header("Reset All Data"),
        "This will remove every course, category, "
        "and assignment from the current app state.",
        "Are you sure you want to continue?",
        Button("Yes, Reset Everything", "reset_data"),
        Button("Cancel", "index")
    ])


@route
def reset_data(state: State) -> Page:
    state.courses = []
    state.selected_course = 0
    state.target_grade = 85.0
    state.current_grade = 0.0
    state.page = "home"

    return index(state)


# =====================================================
# COURSE MANAGEMENT
# =====================================================

@route
def new_course_page(state: State) -> Page:
    return Page(state, [
        Header("Add a New Course"),
        "Course name:",
        TextBox("course_name"),
        Button("Save Course", "add_course"),
        Button("Back Home", "index")
    ])


@route
def add_course(state: State, course_name: str) -> Page:
    course_name = course_name.strip()

    if course_name == "":
        return notice(
            state,
            "Invalid Course Name",
            "Course name cannot be empty.",
            "new_course_page"
        )

    for course in state.courses:
        if course.name.lower() == course_name.lower():
            return notice(
                state,
                "Course Already Exists",
                "A course with that name already exists.",
                "new_course_page"
            )

    state.courses.append(Course(course_name))
    state.selected_course = len(state.courses) - 1

    return course_dashboard(state)


@route
def select_course(
    state: State,
    course_choice: str
) -> Page:

    course_index = read_choice_index(course_choice)

    if course_index < 0 or course_index >= len(state.courses):
        return index(state)

    state.selected_course = course_index
    return course_dashboard(state)


# =====================================================
# EDIT COURSE NAME
# =====================================================

@route
def edit_course_name_page(state: State) -> Page:
    course = get_selected_course(state)

    return Page(state, [
        Header("Edit Course Name"),
        "Enter the new course name:",
        TextBox("new_course_name", course.name),
        Button("Save Changes", "update_course_name"),
        Button("Cancel", "course_dashboard")
    ])


@route
def update_course_name(
    state: State,
    new_course_name: str
) -> Page:

    course = get_selected_course(state)
    new_course_name = new_course_name.strip()

    if new_course_name == "":
        return notice(
            state,
            "Invalid Course Name",
            "Course name cannot be empty.",
            "edit_course_name_page"
        )

    for i in range(len(state.courses)):
        if i != state.selected_course:
            if (
                state.courses[i].name.lower()
                == new_course_name.lower()
            ):
                return notice(
                    state,
                    "Course Already Exists",
                    "Another course already has that name.",
                    "edit_course_name_page"
                )

    course.name = new_course_name
    return course_dashboard(state)


# =====================================================
# COURSE DASHBOARD
# =====================================================

@route
def course_dashboard(state: State) -> Page:
    course = get_selected_course(state)
    current = calculate_current_grade(course)

    content = [
        Header(course.name),
        Button("Edit Course Name", "edit_course_name_page"),
        Header("Current Grade", 2)
    ]

    if current is None:
        state.current_grade = 0.0
        content.append("No grades have been entered yet.")

    else:
        state.current_grade = current
        content.append(str(round(current, 2)) + "%")

    content.extend([
        "Grading weights total: "
        + str(round(category_weight_total(course), 2)) + "%",

        "Assignments entered: "
        + str(len(course.assignments)),

        Header("Manage Your Course", 2),

        Button("Manage Categories", "categories_page"),

        Button("Add One Assignment", "add_assignment_page"),

        # Main improvement based on user feedback.
        Button("Bulk Add Assignments", "bulk_add_page"),

        Button("View Assignments", "assignments_page"),

        Button("Grade Goal Calculator", "calculator_page"),

        Button("Back Home", "index")
    ])

    return Page(state, content)


# =====================================================
# CATEGORY MANAGEMENT
# =====================================================

@route
def categories_page(state: State) -> Page:
    course = get_selected_course(state)

    content = [
        Header("Grading Categories"),
        Header(course.name, 2)
    ]

    if len(course.categories) == 0:
        content.append("No grading categories added yet.")

    for category in course.categories:
        content.append(Header(category.name, 3))

        content.append(
            "Weight: " + str(category.weight) + "%"
        )

        if category.drop_lowest:
            content.append("Drop lowest assignment: Yes")
        else:
            content.append("Drop lowest assignment: No")

        average = calculate_category_average(
            course, category
        )

        if average is None:
            content.append("Current category grade: No grades")
        else:
            content.append(
                "Current category grade: "
                + str(round(average, 2)) + "%"
            )

    content.extend([
        "Total weight: "
        + str(round(category_weight_total(course), 2)) + "%",

        Button("Add Category", "add_category_page"),
        Button("Edit Category Name", "edit_category_name_page"),
        Button("Edit Category Weight", "edit_weight_page"),
        Button("Back to Course", "course_dashboard")
    ])

    return Page(state, content)


@route
def add_category_page(state: State) -> Page:
    return Page(state, [
        Header("Add Grading Category"),

        "Category name (Exams, Homework, Quizzes, etc.):",
        TextBox("category_name"),

        "Category weight (%):",
        TextBox("category_weight", 0, kind="number"),

        "Optional:",
        CheckBox("drop_lowest"),
        "Drop the lowest assignment in this category",

        Button("Save Category", "add_category"),
        Button("Back", "categories_page")
    ])


@route
def add_category(
    state: State,
    category_name: str,
    category_weight: float,
    drop_lowest: bool
) -> Page:

    course = get_selected_course(state)
    category_name = category_name.strip()

    if category_name == "":
        return notice(
            state,
            "Invalid Category",
            "Category name cannot be empty.",
            "add_category_page"
        )

    if (
        not math.isfinite(category_weight)
        or category_weight <= 0
        or category_weight > 100
    ):
        return notice(
            state,
            "Invalid Weight",
            "Weight must be greater than 0 and at most 100.",
            "add_category_page"
        )

    for category in course.categories:
        if category.name.lower() == category_name.lower():
            return notice(
                state,
                "Duplicate Category",
                "That category already exists.",
                "add_category_page"
            )

    new_total = (
        category_weight_total(course)
        + category_weight
    )

    if new_total > 100.001:
        return notice(
            state,
            "Invalid Weight",
            "Total category weights cannot exceed 100%.",
            "add_category_page"
        )

    course.categories.append(
        GradeCategory(
            category_name,
            category_weight,
            drop_lowest
        )
    )

    return categories_page(state)


# =====================================================
# EDIT CATEGORY NAME
# =====================================================

@route
def edit_category_name_page(state: State) -> Page:
    course = get_selected_course(state)

    if len(course.categories) == 0:
        return notice(
            state,
            "No Categories",
            "Add a category before editing its name.",
            "categories_page"
        )

    return Page(state, [
        Header("Edit Category Name"),

        "Choose the category:",
        SelectBox(
            "category_choice",
            category_choices(course)
        ),

        "Enter the new category name:",
        TextBox("new_category_name"),

        Button("Save Changes", "update_category_name"),
        Button("Cancel", "categories_page")
    ])


@route
def update_category_name(
    state: State,
    category_choice: str,
    new_category_name: str
) -> Page:

    course = get_selected_course(state)
    new_category_name = new_category_name.strip()

    if new_category_name == "":
        return notice(
            state,
            "Invalid Category Name",
            "Category name cannot be empty.",
            "edit_category_name_page"
        )

    category_index = read_choice_index(category_choice)
    category = course.categories[category_index]

    for i in range(len(course.categories)):
        if i != category_index:
            if (
                course.categories[i].name.lower()
                == new_category_name.lower()
            ):
                return notice(
                    state,
                    "Category Already Exists",
                    "Another category already has that name.",
                    "edit_category_name_page"
                )

    old_name = category.name
    category.name = new_category_name

    # Update existing assignments when a category
    # changes its name.
    for assignment in course.assignments:
        if assignment.category == old_name:
            assignment.category = new_category_name

    return categories_page(state)


# =====================================================
# EDIT CATEGORY WEIGHT
# =====================================================

@route
def edit_weight_page(state: State) -> Page:
    course = get_selected_course(state)

    if len(course.categories) == 0:
        return notice(
            state,
            "No Categories",
            "Add a category first.",
            "categories_page"
        )

    return Page(state, [
        Header("Edit Category Weight"),

        "Choose category:",
        SelectBox(
            "category_choice",
            category_choices(course)
        ),

        "New weight (%):",
        TextBox("new_weight", 20, kind="number"),

        Button("Update Weight", "update_weight"),
        Button("Back", "categories_page")
    ])


@route
def update_weight(
    state: State,
    category_choice: str,
    new_weight: float
) -> Page:

    course = get_selected_course(state)

    if (
        not math.isfinite(new_weight)
        or new_weight <= 0
        or new_weight > 100
    ):
        return notice(
            state,
            "Invalid Weight",
            "Weight must be greater than 0 and at most 100.",
            "edit_weight_page"
        )

    index_number = read_choice_index(category_choice)
    category = course.categories[index_number]

    new_total = (
        category_weight_total(course)
        - category.weight
        + new_weight
    )

    if new_total > 100.001:
        return notice(
            state,
            "Invalid Weight",
            "Total category weights cannot exceed 100%.",
            "edit_weight_page"
        )

    category.weight = new_weight
    return categories_page(state)


# =====================================================
# ADD ONE ASSIGNMENT
# =====================================================

@route
def add_assignment_page(state: State) -> Page:
    course = get_selected_course(state)

    if len(course.categories) == 0:
        return Page(state, [
            Header("No Categories"),
            "Add a grading category before adding assignments.",
            Button("Add Category", "add_category_page"),
            Button("Back", "course_dashboard")
        ])

    return Page(state, [
        Header("Add Assignment"),

        "Assignment name:",
        TextBox("assignment_name"),

        "Assignment category:",
        SelectBox(
            "category_choice",
            category_choices(course)
        ),

        "Points earned:",
        TextBox("earned_points", 0, kind="number"),

        "Total possible points:",
        TextBox("possible_points", 100, kind="number"),

        Button("Save Assignment", "save_assignment"),
        Button("Back", "course_dashboard")
    ])


@route
def save_assignment(
    state: State,
    assignment_name: str,
    category_choice: str,
    earned_points: float,
    possible_points: float
) -> Page:

    course = get_selected_course(state)
    assignment_name = assignment_name.strip()

    if assignment_name == "":
        return notice(
            state,
            "Invalid Assignment",
            "Assignment name cannot be empty.",
            "add_assignment_page"
        )

    if (
        not math.isfinite(earned_points)
        or not math.isfinite(possible_points)
    ):
        return notice(
            state,
            "Invalid Points",
            "Enter valid numeric point values.",
            "add_assignment_page"
        )

    if possible_points <= 0:
        return notice(
            state,
            "Invalid Points",
            "Possible points must be above zero.",
            "add_assignment_page"
        )

    if earned_points < 0 or earned_points > possible_points:
        return notice(
            state,
            "Invalid Points",
            "Earned points must be between 0 and possible points.",
            "add_assignment_page"
        )

    category_index = read_choice_index(category_choice)
    category_name = course.categories[category_index].name

    # Avoid duplicate assignments in the same category.
    for assignment in course.assignments:
        if (
            assignment.name.lower() == assignment_name.lower()
            and assignment.category.lower() == category_name.lower()
        ):
            return notice(
                state,
                "Duplicate Assignment",
                "An assignment with this name already exists "
                "in the selected category.",
                "add_assignment_page"
            )

    course.assignments.append(
        Assignment(
            assignment_name,
            earned_points,
            possible_points,
            category_name
        )
    )

    return assignments_page(state)


# =====================================================
# BULK IMPORT: SHARED INSTRUCTIONS
# =====================================================

def bulk_instructions(course: Course) -> list:
    content = [
        Header("Required Format", 2),

        "Each row needs four values:",
        "Name, Category, Earned Points, Possible Points",

        Header("Example", 3),

        PreformattedText(
            "Name,Category,Earned,Possible\n"
            "Quiz 1,Quizzes,18,20\n"
            "Quiz 2,Quizzes,17,20\n"
            "Exam 1,Exams,88,100\n"
            "Homework 1,Homework,45,50"
        ),

        "The first header row is optional.",

        "Category names must match your course categories.",

        Header("Available Categories", 3)
    ]

    for category in course.categories:
        content.append(category.name)

    return content


# =====================================================
# BULK IMPORT: CHECK ALL ASSIGNMENTS
# =====================================================

def parse_bulk_assignments(
    course: Course,
    text: str
) -> tuple[list[Assignment], list[str]]:

    new_assignments = []
    errors = []

    # Keep track of existing assignments to prevent
    # accidental duplicates.
    seen = []

    for assignment in course.assignments:
        seen.append((
            assignment.category.lower(),
            assignment.name.lower()
        ))

    # Read pasted text or the contents of a CSV file.
    cleaned_text = text.lstrip("\ufeff")

    reader = csv.reader(
        io.StringIO(cleaned_text),
        skipinitialspace=True,
        strict=True
    )

    first_row = True

    try:
        for row in reader:
            line_number = reader.line_num

            # Skip completely empty rows.
            if len(row) == 0:
                continue

            if all(value.strip() == "" for value in row):
                continue

            # Allow a column header at the beginning.
            if first_row and len(row) == 4:
                first = row[0].strip().lower()
                second = row[1].strip().lower()

                if (
                    first in ("name", "assignment name")
                    and second in ("category", "assignment type")
                ):
                    first_row = False
                    continue

            first_row = False

            # Require four values for every assignment.
            if len(row) != 4:
                errors.append(
                    "Line " + str(line_number)
                    + ": Expected 4 comma-separated values."
                )
                continue

            name = row[0].strip()
            entered_category = row[1].strip()

            if name == "":
                errors.append(
                    "Line " + str(line_number)
                    + ": Assignment name is missing."
                )
                continue

            # Find the category for this course.
            matching_category = None

            for category in course.categories:
                if (
                    category.name.lower()
                    == entered_category.lower()
                ):
                    matching_category = category.name
                    break

            if matching_category is None:
                errors.append(
                    "Line " + str(line_number)
                    + ": Unknown category '"
                    + entered_category + "'."
                )
                continue

            # Convert the point values.
            try:
                earned = float(row[2].strip())
                possible = float(row[3].strip())

            except ValueError:
                errors.append(
                    "Line " + str(line_number)
                    + ": Points must be numbers."
                )
                continue

            # Validate the point values.
            if (
                not math.isfinite(earned)
                or not math.isfinite(possible)
            ):
                errors.append(
                    "Line " + str(line_number)
                    + ": Points must be finite numbers."
                )
                continue

            if possible <= 0:
                errors.append(
                    "Line " + str(line_number)
                    + ": Possible points must be greater than zero."
                )
                continue

            if earned < 0 or earned > possible:
                errors.append(
                    "Line " + str(line_number)
                    + ": Earned points must be between "
                    "0 and possible points."
                )
                continue

            # Prevent duplicates in the current import
            # and in assignments already saved.
            key = (
                matching_category.lower(),
                name.lower()
            )

            if key in seen:
                errors.append(
                    "Line " + str(line_number)
                    + ": Duplicate assignment '"
                    + name + "' in " + matching_category + "."
                )
                continue

            seen.append(key)

            # Build the assignment but do not save it yet.
            new_assignments.append(
                Assignment(
                    name,
                    earned,
                    possible,
                    matching_category
                )
            )

    except csv.Error:
        errors.append(
            "The CSV text has a formatting error. "
            "Check that commas and quotation marks are correct."
        )

    return new_assignments, errors


# =====================================================
# BULK ADD MAIN PAGE
# =====================================================

@route
def bulk_add_page(state: State) -> Page:
    course = get_selected_course(state)

    if len(course.categories) == 0:
        return Page(state, [
            Header("Bulk Add Assignments"),
            "You need to add grading categories first.",
            Button("Add Category", "add_category_page"),
            Button("Back to Course", "course_dashboard")
        ])

    content = [
        Header("Bulk Add Assignments"),
        Header(course.name, 2),

        "Add several assignments at once instead of "
        "entering them one by one.",

        Button(
            "Paste Multiple Assignments",
            "paste_assignments_page"
        ),

        Button(
            "Upload a CSV File",
            "upload_csv_page"
        )
    ]

    content.extend(bulk_instructions(course))

    content.append(
        Button("Back to Course", "course_dashboard")
    )

    return Page(state, content)


# =====================================================
# BULK ADD: PASTE ASSIGNMENTS
# =====================================================

@route
def paste_assignments_page(state: State) -> Page:
    course = get_selected_course(state)

    content = [
        Header("Paste Multiple Assignments"),
        Header(course.name, 2),

        "Paste one assignment per line.",

        "Example: Quiz 1, Quizzes, 18, 20",

        TextArea(
            "bulk_text",
            "",
            rows=12,
            cols=50
        ),

        Button(
            "Import Assignments",
            "import_pasted_assignments"
        ),

        Button("Back", "bulk_add_page")
    ]

    content.extend(bulk_instructions(course))

    return Page(state, content)


@route
def import_pasted_assignments(
    state: State,
    bulk_text: str
) -> Page:

    return process_bulk_import(state, bulk_text)


# =====================================================
# BULK ADD: UPLOAD CSV FILE
# =====================================================

@route
def upload_csv_page(state: State) -> Page:
    course = get_selected_course(state)

    content = [
        Header("Upload Assignment CSV"),
        Header(course.name, 2),

        "Choose a CSV file from your device.",

        "Use four columns: "
        "Name, Category, Earned, Possible",

        FileUpload(
            "uploaded_csv",
            accept=".csv,.txt"
        ),

        Button(
            "Import CSV File",
            "import_csv_assignments"
        ),

        Button("Back", "bulk_add_page")
    ]

    content.extend(bulk_instructions(course))

    return Page(state, content)


@route
def import_csv_assignments(
    state: State,
    uploaded_csv: str
) -> Page:

    # Drafter provides the file contents as text.
    return process_bulk_import(state, uploaded_csv)


# =====================================================
# BULK ADD: VALIDATE AND SAVE
# =====================================================

def process_bulk_import(
    state: State,
    text: str
) -> Page:

    course = get_selected_course(state)

    new_assignments, errors = parse_bulk_assignments(
        course, text
    )

    if len(new_assignments) == 0 and len(errors) == 0:
        errors.append(
            "No assignments were found. "
            "Enter at least one assignment."
        )

    # If there is any error, nothing is imported.
    if len(errors) > 0:
        content = [
            Header("Import Failed"),
            "No assignments were added.",
            "Correct the following errors:",
            Header("Errors Found", 2)
        ]

        for error in errors:
            content.append(error)

        # Keep the pasted or uploaded text so the
        # student can correct errors without starting over.
        content.extend([
            Header("Correct Your Assignments", 2),

            TextArea(
                "bulk_text",
                text,
                rows=12,
                cols=50
            ),

            Button(
                "Try Import Again",
                "import_pasted_assignments"
            ),

            Button("Back", "bulk_add_page")
        ])

        return Page(state, content)

    # Save everything after all rows pass validation.
    for assignment in new_assignments:
        course.assignments.append(assignment)

    current = calculate_current_grade(course)

    content = [
        Header("Import Successful!"),

        str(len(new_assignments))
        + " assignments added to "
        + course.name + ".",

        Header("Imported Assignments", 2)
    ]

    for assignment in new_assignments:
        content.append(
            assignment.name
            + " | "
            + assignment.category
            + " | "
            + str(assignment.earned_points)
            + "/"
            + str(assignment.possible_points)
        )

    # Show the updated weighted grade.
    if current is not None:
        state.current_grade = current

        content.append(
            "Updated course grade: "
            + str(round(current, 2)) + "%"
        )

    content.extend([
        Button(
            "View All Assignments",
            "assignments_page"
        ),

        Button(
            "Import More",
            "bulk_add_page"
        ),

        Button(
            "Back to Course",
            "course_dashboard"
        )
    ])

    return Page(state, content)


# =====================================================
# VIEW ASSIGNMENTS
# =====================================================

@route
def assignments_page(state: State) -> Page:
    course = get_selected_course(state)

    content = [
        Header("Assignments"),
        Header(course.name, 2)
    ]

    if len(course.assignments) == 0:
        content.append("No assignments have been added.")

    for assignment in course.assignments:
        percent = (
            assignment.earned_points
            / assignment.possible_points
        ) * 100

        content.append(Header(assignment.name, 3))

        content.append(
            "Category: " + assignment.category
        )

        content.append(
            "Score: "
            + str(assignment.earned_points)
            + " / "
            + str(assignment.possible_points)
            + " ("
            + str(round(percent, 2))
            + "%)"
        )

    content.extend([
        Button("Add One Assignment", "add_assignment_page"),
        Button("Bulk Add Assignments", "bulk_add_page"),
        Button("Back to Course", "course_dashboard")
    ])

    return Page(state, content)


# =====================================================
# GRADE GOAL CALCULATOR MENU
# =====================================================

@route
def calculator_page(state: State) -> Page:
    course = get_selected_course(state)

    content = [
        Header("Grade Goal Calculator"),
        Header(course.name, 2),

        "Enter how many points are still available "
        "in each category before calculating your goals."
    ]

    for category in course.categories:
        content.append(Header(category.name, 3))

        content.append(
            "Weight: " + str(category.weight) + "%"
        )

        content.append(
            "Remaining points: "
            + str(category.remaining_points)
        )

        content.append(
            "Expected future score: "
            + str(category.expected_score) + "%"
        )

    content.extend([
        Button(
            "Set Remaining Points",
            "remaining_points_page"
        ),

        Button(
            "Set Expected Scores",
            "expected_scores_page"
        ),

        Button(
            "Calculate Same Score Across All Categories",
            "target_grade_page"
        ),

        Button(
            "Calculate Score for One Assignment Type",
            "specific_grade_page"
        ),

        Button("Back to Course", "course_dashboard")
    ])

    return Page(state, content)


# =====================================================
# REMAINING ASSIGNMENT POINTS
# =====================================================

@route
def remaining_points_page(state: State) -> Page:
    course = get_selected_course(state)

    if len(course.categories) == 0:
        return notice(
            state,
            "No Categories",
            "Add grading categories first.",
            "calculator_page"
        )

    return Page(state, [
        Header("Plan Remaining Work"),

        "Choose an assignment type:",

        SelectBox(
            "category_choice",
            category_choices(course)
        ),

        "Total possible points remaining in this category:",

        TextBox(
            "remaining_points",
            0,
            kind="number"
        ),

        Button(
            "Save Remaining Points",
            "save_remaining_points"
        ),

        Button("Back", "calculator_page")
    ])


@route
def save_remaining_points(
    state: State,
    category_choice: str,
    remaining_points: float
) -> Page:

    if (
        not math.isfinite(remaining_points)
        or remaining_points < 0
    ):
        return notice(
            state,
            "Invalid Points",
            "Remaining points must be zero or greater.",
            "remaining_points_page"
        )

    course = get_selected_course(state)
    category_index = read_choice_index(category_choice)

    course.categories[category_index].remaining_points = (
        remaining_points
    )

    return calculator_page(state)


# =====================================================
# EXPECTED FUTURE SCORES
# =====================================================

@route
def expected_scores_page(state: State) -> Page:
    course = get_selected_course(state)

    content = [
        Header("Expected Future Scores"),

        "These are the scores you think you will earn "
        "on remaining assignments."
    ]

    for category in course.categories:
        content.append(
            category.name
            + ": "
            + str(category.expected_score)
            + "%"
        )

    content.extend([
        Button(
            "Edit Expected Score",
            "edit_expected_score_page"
        ),

        Button("Back", "calculator_page")
    ])

    return Page(state, content)


@route
def edit_expected_score_page(state: State) -> Page:
    course = get_selected_course(state)

    if len(course.categories) == 0:
        return notice(
            state,
            "No Categories",
            "Add categories first.",
            "calculator_page"
        )

    return Page(state, [
        Header("Edit Expected Score"),

        "Select an assignment type:",

        SelectBox(
            "category_choice",
            category_choices(course)
        ),

        "Expected percentage on remaining assignments:",

        TextBox(
            "expected_score",
            90,
            kind="number"
        ),

        Button(
            "Save Expected Score",
            "save_expected_score"
        ),

        Button("Back", "expected_scores_page")
    ])


@route
def save_expected_score(
    state: State,
    category_choice: str,
    expected_score: float
) -> Page:

    if (
        not math.isfinite(expected_score)
        or expected_score < 0
        or expected_score > 100
    ):
        return notice(
            state,
            "Invalid Score",
            "Expected score must be between 0 and 100.",
            "edit_expected_score_page"
        )

    course = get_selected_course(state)
    category_index = read_choice_index(category_choice)

    course.categories[category_index].expected_score = (
        expected_score
    )

    return expected_scores_page(state)


# =====================================================
# CALCULATOR 1:
# SAME SCORE ON ALL REMAINING WORK
# =====================================================

@route
def target_grade_page(state: State) -> Page:
    return Page(state, [
        Header("Calculate Needed Average"),

        "What final course grade do you want?",

        TextBox(
            "target_grade",
            state.target_grade,
            kind="number"
        ),

        Button(
            "Calculate Required Average",
            "calculate_required_grade"
        ),

        Button("Back", "calculator_page")
    ])


@route
def calculate_required_grade(
    state: State,
    target_grade: float
) -> Page:

    course = get_selected_course(state)

    if (
        not math.isfinite(target_grade)
        or target_grade < 0
        or target_grade > 100
    ):
        return notice(
            state,
            "Invalid Target",
            "Target grade must be between 0 and 100.",
            "target_grade_page"
        )

    if not weights_are_valid(course):
        return notice(
            state,
            "Invalid Category Weights",
            "Category weights must total 100%.",
            "categories_page"
        )

    state.target_grade = target_grade

    fixed_contribution = 0.0
    remaining_fraction = 0.0

    for category in course.categories:
        earned, possible = get_counted_points(
            course, category
        )

        total_possible = (
            possible + category.remaining_points
        )

        if total_possible <= 0:
            return notice(
                state,
                "Missing Grade Information",
                "Add an assignment or enter remaining points "
                "for " + category.name + ".",
                "remaining_points_page"
            )

        weight_fraction = category.weight / 100

        fixed_contribution += (
            weight_fraction
            * earned
            / total_possible
        )

        remaining_fraction += (
            weight_fraction
            * category.remaining_points
            / total_possible
        )

    # If no work is remaining, calculate the final grade.
    if remaining_fraction == 0:
        final_grade = fixed_contribution * 100

        return Page(state, [
            Header("Grade Goal Results"),
            "No remaining assignment points were entered.",
            "Calculated final grade: "
            + str(round(final_grade, 2))
            + "%",
            Button("Back", "calculator_page")
        ])

    needed_fraction = (
        target_grade / 100 - fixed_contribution
    ) / remaining_fraction

    needed_percent = needed_fraction * 100

    content = [
        Header("Grade Goal Results"),

        "Target final grade: "
        + str(round(target_grade, 2))
        + "%"
    ]

    if needed_percent > 100:
        content.append(
            "The target is not achievable with scores "
            "of 100% or less on the remaining work."
        )
        content.append(
            "Required average would be "
            + str(round(needed_percent, 2)) + "%."
        )

    elif needed_percent <= 0:
        content.append(
            "You can reach your target even with 0% "
            "on the remaining work."
        )

    else:
        content.append(
            "Needed average on all remaining work: "
            + str(round(needed_percent, 2)) + "%"
        )

    content.append(Header("Assignment Type Goals", 2))

    for category in course.categories:
        if category.remaining_points > 0:
            content.append(Header(category.name, 3))

            if 0 < needed_percent <= 100:
                needed_points = (
                    category.remaining_points
                    * needed_fraction
                )

                content.append(
                    "Needed percentage: "
                    + str(round(needed_percent, 2))
                    + "%"
                )

                content.append(
                    "Needed points: "
                    + str(round(needed_points, 2))
                    + " / "
                    + str(category.remaining_points)
                )
            else:
                content.append(
                    "Remaining possible points: "
                    + str(category.remaining_points)
                )

    content.extend([
        "This calculation assumes the same percentage "
        "on all remaining assignment types.",

        Button(
            "Try Another Target",
            "target_grade_page"
        ),

        Button("Back", "calculator_page")
    ])

    return Page(state, content)


# =====================================================
# CALCULATOR 2:
# SOLVE FOR ONE ASSIGNMENT TYPE
# =====================================================

@route
def specific_grade_page(state: State) -> Page:
    course = get_selected_course(state)

    choices = []

    for i in range(len(course.categories)):
        category = course.categories[i]

        if category.remaining_points > 0:
            choices.append(
                str(i) + ": " + category.name
            )

    if len(choices) == 0:
        return Page(state, [
            Header("No Remaining Work"),
            "Enter remaining points for at least one category.",
            Button(
                "Set Remaining Points",
                "remaining_points_page"
            )
        ])

    return Page(state, [
        Header("Calculate a Specific Grade"),

        "Target final course grade:",

        TextBox(
            "target_grade",
            state.target_grade,
            kind="number"
        ),

        "Which assignment type should we solve for?",

        SelectBox("category_choice", choices),

        Button(
            "Calculate Needed Score",
            "calculate_specific_grade"
        ),

        Button(
            "Edit Expected Scores",
            "expected_scores_page"
        ),

        Button("Back", "calculator_page")
    ])


@route
def calculate_specific_grade(
    state: State,
    target_grade: float,
    category_choice: str
) -> Page:

    course = get_selected_course(state)

    if (
        not math.isfinite(target_grade)
        or target_grade < 0
        or target_grade > 100
    ):
        return notice(
            state,
            "Invalid Target",
            "Target grade must be between 0 and 100.",
            "specific_grade_page"
        )

    if not weights_are_valid(course):
        return notice(
            state,
            "Invalid Weights",
            "Category weights must total 100%.",
            "categories_page"
        )

    state.target_grade = target_grade

    selected_index = read_choice_index(category_choice)
    selected_category = course.categories[selected_index]

    if selected_category.remaining_points <= 0:
        return notice(
            state,
            "No Remaining Work",
            "The selected category has no remaining points.",
            "specific_grade_page"
        )

    other_contributions = 0.0

    # Calculate the projected contribution from
    # every category except the selected one.
    for i in range(len(course.categories)):
        if i != selected_index:
            category = course.categories[i]

            earned, possible = get_counted_points(
                course, category
            )

            remaining = category.remaining_points
            final_possible = possible + remaining

            if final_possible <= 0:
                return notice(
                    state,
                    "Missing Grade Information",
                    "Enter existing or remaining points for "
                    + category.name + ".",
                    "remaining_points_page"
                )

            expected_points = (
                remaining
                * category.expected_score
                / 100
            )

            projected_category_grade = (
                (earned + expected_points)
                / final_possible
            ) * 100

            other_contributions += (
                projected_category_grade
                * category.weight
                / 100
            )

    # Calculate what is needed in the selected category.
    earned, possible = get_counted_points(
        course, selected_category
    )

    remaining = selected_category.remaining_points
    final_possible = possible + remaining
    weight_fraction = selected_category.weight / 100

    required_category_grade = (
        target_grade - other_contributions
    ) / weight_fraction

    required_future_points = (
        required_category_grade / 100
    ) * final_possible - earned

    required_percent = (
        required_future_points / remaining
    ) * 100

    content = [
        Header("Grade Goal Results"),

        "Target final grade: "
        + str(round(target_grade, 2))
        + "%",

        Header(selected_category.name, 2)
    ]

    if required_percent > 100:
        content.append(
            "This target is not achievable with the "
            "expected scores entered for the other categories."
        )

        content.append(
            "Required percentage would be "
            + str(round(required_percent, 2))
            + "%."
        )

    elif required_percent <= 0:
        content.append(
            "You can reach your target even with 0% "
            "on the remaining work in this category."
        )

    else:
        content.append(
            "You need an average of "
            + str(round(required_percent, 2))
            + "% on the remaining "
            + selected_category.name.lower()
            + "."
        )

        content.append(
            "Equivalent points needed: "
            + str(round(required_future_points, 2))
            + " / "
            + str(remaining)
        )

    content.append(
        Header("Expected Scores in Other Categories", 2)
    )

    for i in range(len(course.categories)):
        if i != selected_index:
            category = course.categories[i]

            if category.remaining_points > 0:
                content.append(
                    category.name + ": "
                    + str(category.expected_score)
                    + "%"
                )

    content.extend([
        "Results assume the expected scores shown above "
        "on the remaining work in the other categories.",

        Button(
            "Try Another Category",
            "specific_grade_page"
        ),

        Button(
            "Change Expected Scores",
            "expected_scores_page"
        ),

        Button("Back", "calculator_page")
    ])

    return Page(state, content)


# =====================================================
# WEBSITE DESIGN
# =====================================================

# IMPORTANT:
# Do NOT call set_website_style("none").
# The app uses Drafter's default theme with custom CSS.

add_website_css("""
#drafter-body-- {
    max-width: 700px;
    margin: 20px auto;
    padding: 18px;
    background-color: #f1f4f8;
    border: 1px solid #cbd5e1;
    border-radius: 10px;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
    color: #172033;
}

#drafter-body-- h1 {
    background-color: #142d4e;
    color: white;
    text-align: center;
    padding: 15px;
    border-radius: 8px;
    font-size: 24px;
    margin-bottom: 18px;
}

#drafter-body-- h2 {
    color: #142d4e;
    border-bottom: 1px solid #cbd5e1;
    padding-bottom: 7px;
    margin-top: 22px;
}

#drafter-body-- h3 {
    color: #334155;
    margin-top: 16px;
}

#drafter-body-- button {
    background-color: #ffffff;
    color: #142d4e;
    border: 1px solid #94a3b8;
    border-radius: 6px;
    padding: 10px 15px;
    margin: 5px 4px;
    font-size: 14px;
    font-weight: bold;
    cursor: pointer;
}

#drafter-body-- button:hover {
    background-color: #dbeafe;
    border-color: #2563eb;
}

#drafter-body-- input,
#drafter-body-- select,
#drafter-body-- textarea {
    background-color: white;
    color: #172033;
    border: 1px solid #94a3b8;
    border-radius: 6px;
    padding: 9px;
    font-size: 15px;
    max-width: 100%;
    box-sizing: border-box;
}

#drafter-body-- textarea {
    display: block;
    width: 100%;
    min-height: 200px;
    resize: vertical;
    font-family: monospace;
    line-height: 1.5;
}

#drafter-body-- pre {
    background-color: #ffffff;
    border: 1px solid #cbd5e1;
    padding: 12px;
    border-radius: 6px;
    overflow-x: auto;
    font-size: 13px;
}

#drafter-body-- p {
    line-height: 1.6;
}

@media (max-width: 600px) {
    #drafter-body-- {
        margin: 5px;
        padding: 12px;
    }

    #drafter-body-- button {
        max-width: 100%;
    }

    #drafter-body-- textarea {
        width: 100%;
    }
}
""")


# =====================================================
# START APPLICATION
# =====================================================

start_server(State())
