![](Pasted%20image%2020251227150201.png)

```
<?php

session_start();

if (!isset($_SESSION['loggedin']) || $_SESSION['loggedin'] !== true) {
    echo json_encode(['status' => 'error', 'message' => 'Unauthorized access. Please log in.']);
    exit();
}

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $yaraCode = $_POST['yara_code'] ?? '';
    $fileName = $_POST['file_name'] ?? '';
    $arguments = $_POST['arguments'] ?? '';

    $rulesDir = 'C:\\YARATester\\Rules\\'; 
    $malwareDir = 'C:\\YARATester\\malware\\'; 

    if (!is_dir($rulesDir)) {
        mkdir($rulesDir, 0777, true);
    }

    if (empty($fileName)) {
        $fileName = date("Ymd_His") . "Rule.yar";
    } else {
        if (pathinfo($fileName, PATHINFO_EXTENSION) !== 'yar') {
            $fileName .= '.yar';
        }
    }

    $filePath = $rulesDir . $fileName;

    if (file_put_contents($filePath, $yaraCode) === false) {
        echo json_encode(['status' => 'error', 'message' => 'Failed to save YARA rule file.']);
        exit();
    }

    $yaraExecutable = __DIR__ . '\\yara64.exe'; 

    if (!is_dir($malwareDir)) {
        echo json_encode(['status' => 'error', 'message' => 'Malware directory does not exist: ' . $malwareDir]);
        exit();
    }

    $cleanedMalwareDir = rtrim($malwareDir, '\\');

    $command = "\"{$yaraExecutable}\" {$arguments} \"{$filePath}\" \"{$cleanedMalwareDir}\" 2>&1";

    $output = shell_exec($command);

    if ($output === null) {
        $output = "Error: Command execution failed or returned no output. Check if yara64.exe exists and paths are correct.";
        echo json_encode(['status' => 'error', 'message' => $output]);
    } else {
        echo json_encode(['status' => 'success', 'message' => 'YARA rule built and executed successfully.', 'output' => $output]);
    }

} else {
    echo json_encode(['status' => 'error', 'message' => 'Invalid request method.']);
}
?>
```

![](Pasted%20image%2020251227155930.png)

![](Pasted%20image%2020251227160227.png)


![](Pasted%20image%2020251227161104.png)

