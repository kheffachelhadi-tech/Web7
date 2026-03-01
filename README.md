
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>GPA Calculatorà</title>

<!-- Bootstrap CSS -->
<link rel="stylesheet"
href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css">

<!-- jQuery -->
<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>

<script src="script.js" defer></script>
</head>

<body class="bg-light">
  <script>
    $(document).ready(function () {

    // Add new course row
    $("#addCourse").click(function () {

        let row = $(".course-row").first().clone();

        row.find("input").val("");

        row.append(`
            <div class="col-auto">
                <button type="button" class="btn btn-danger remove-row">X</button>
            </div>
        `);

        $("#courses").append(row);
    });

    // Remove row
    $(document).on("click", ".remove-row", function () {
        if ($(".course-row").length > 1) {
            $(this).closest(".course-row").remove();
        }
    });

    // Submit form via AJAX
    $("#gpaForm").submit(function (e) {
        e.preventDefault();

        let valid = true;

        $("input[name='course[]']").each(function () {
            if ($(this).val().trim() === "") valid = false;
        });

        $("input[name='credits[]']").each(function () {
            if (isNaN($(this).val()) || parseFloat($(this).val()) <= 0) {
                valid = false;
            }
        });

        if (!valid) {
            $("#result").html(`
                <div class="alert alert-warning">
                    Please fill all fields correctly.
                </div>
            `);
            return;
        }

        $.ajax({
            url: "calculate.php",
            type: "POST",
            data: $(this).serialize(),
            dataType: "json",

            success: function (response) {

                if (response.success) {

                    let alertClass = "alert-info";

                    if (response.gpa >= 3.7) {
                        alertClass = "alert-success";
                    } else if (response.gpa >= 3.0) {
                        alertClass = "alert-info";
                    } else if (response.gpa >= 2.0) {
                        alertClass = "alert-warning";
                    } else {
                        alertClass = "alert-danger";
                    }

                    $("#result").html(`
                        <div class="alert ${alertClass}">
                            ${response.message}
                        </div>
                        ${response.tableHtml}
                    `);

                } else {
                    $("#result").html(`
                        <div class="alert alert-danger">
                            ${response.message}
                        </div>
                    `);
                }
            },

            error: function () {
                $("#result").html(`
                    <div class="alert alert-danger">
                        Server error occurred.
                    </div>
                `);
            }
        });

    });

});// هنا نكتب كود JavaScript
  </script>

<div class="container mt-5">

<h1 class="mb-4 text-primary">GPA Calculator</h1>

<div id="result"></div>

<form id="gpaForm">

<div id="courses">

<div class="form-row course-row mb-2">

<div class="col">
<input type="text" name="course[]" class="form-control"
placeholder="Course name" required>
</div>

<div class="col-2">
<input type="number" name="credits[]" class="form-control"
placeholder="Credits" min="1" required>
</div>

<div class="col-2">
<select name="grade[]" class="form-control">
<option value="4.0">A</option>
<option value="3.0">B</option>
<option value="2.0">C</option>
<option value="1.0">D</option>
<option value="0.0">F</option>
</select>
</div>

</div>
</div>

<button type="button" id="addCourse" class="btn btn-secondary mb-3">
+ Add Course
</button>

<br>

<button type="submit" class="btn btn-primary">
Calculate GPA
</button>

</form>

</div>

<form action="index.php" method="POST">
  <?php
header("Content-Type: application/json");

if (isset($_POST['course'], $_POST['credits'], $_POST['grade'])) {

    $courses = $_POST['course'];
    $credits = $_POST['credits'];
    $grades  = $_POST['grade'];

    $totalPoints  = 0;
    $totalCredits = 0;

    $tableHtml = '<table class="table table-bordered mt-3">';
    $tableHtml .= '
        <thead class="thead-dark">
            <tr>
                <th>Course</th>
                <th>Credits</th>
                <th>Grade</th>
                <th>Grade Points</th>
            </tr>
        </thead>
        <tbody>
    ';

    for ($i = 0; $i < count($courses); $i++) {

        $course = htmlspecialchars($courses[$i]);
        $cr = floatval($credits[$i]);
        $g  = floatval($grades[$i]);

        if ($cr <= 0) continue;

        $pts = $cr * $g;

        $totalPoints  += $pts;
        $totalCredits += $cr;

        $tableHtml .= "
            <tr>
                <td>$course</td>
                <td>$cr</td>
                <td>$g</td>
                <td>$pts</td>
            </tr>
        ";
    }

    $tableHtml .= "</tbody></table>";

    if ($totalCredits > 0) {

        $gpa = $totalPoints / $totalCredits;

        if ($gpa >= 3.7) {
            $interpretation = "Distinction";
        } elseif ($gpa >= 3.0) {
            $interpretation = "Merit";
        } elseif ($gpa >= 2.0) {
            $interpretation = "Pass";
        } else {
            $interpretation = "Fail";
        }

        $message = "Your GPA is " . number_format($gpa, 2) . " ($interpretation).";

        echo json_encode([
            "success" => true,
            "gpa" => $gpa,
            "message" => $message,
            "tableHtml" => $tableHtml
        ]);

    } else {

        echo json_encode([
            "success" => false,
            "message" => "No valid courses entered."
        ]);
    }

} else {

    echo json_encode([
        "success" => false,
        "message" => "Data not received."
    ]);
}

exit;
?>
</body>
</html>
