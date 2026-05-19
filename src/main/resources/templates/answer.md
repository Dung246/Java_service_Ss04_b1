Client nhận về chuỗi [Movie@3a1b2c3d, ...] thay vì Json vì khi gọi [return movies.toString();] 
thì java sẽ gọi [toString()] của từng object Movie. Movie không override [toString()] nên Java hiểu lầm là 
kiểu mặc định của [toString()] là lớp object như kết quả [Movie@3a1b2c3d, ...]  
(gốc rễ vấn đề movies là 1 List<movie>)