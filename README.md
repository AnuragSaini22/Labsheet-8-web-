# Labsheet-8-web-

CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    author VARCHAR(255),
    price DECIMAL(10,2),
    image_url VARCHAR(255)
);

INSERT INTO products (title, author, price, image_url) VALUES 
('The Great Gatsby', 'F. Scott Fitzgerald', 15.99, 'gatsby.jpg'),
('Atomic Habits', 'James Clear', 20.00, 'habits.jpg'),
('Digital Fortress', 'Dan Brown', 12.50, 'fortress.jpg');
<?php
// Database Connection
$host = "localhost";
$user = "root";
$pass = "";
$db   = "bookstore";
$conn = new mysqli($host, $user, $pass, $db);

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

// Fetch Books
$sql = "SELECT * FROM products";
$result = $conn->query($sql);
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lumina Books | Modern Bookstore</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <nav class="navbar">
        <h1 class="logo">Lumina<span>Books</span></h1>
        <ul>
            <li><a href="#">Home</a></li>
            <li><a href="#">Categories</a></li>
            <li><a href="#">Cart</a></li>
        </ul>
    </nav>
</header>

<section class="hero">
    <h2>Your Next Adventure Awaits.</h2>
    <p>Discover thousands of books curated just for you.</p>
</section>

<main class="container">
    <h3 class="section-title">Featured Collections</h3>
    <div class="book-grid">
        <?php while($row = $result->fetch_assoc()): ?>
        <div class="book-card">
            <div class="book-image"></div> <div class="book-info">
                <h4><?php echo $row['title']; ?></h4>
                <p>by <?php echo $row['author']; ?></p>
                <p class="price">$<?php echo $row['price']; ?></p>
                <button class="btn-add">Add to Cart</button>
            </div>
        </div>
        <?php endwhile; ?>
    </div>
</main>

<footer>
    <p>&copy; 2026 Lumina Books. Designed for Accessibility.</p>
</footer>

</body>
</html>
