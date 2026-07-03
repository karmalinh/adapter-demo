# Adapter Pattern Demo (Java)

Demo mẫu **Adapter** design pattern: "Fitting square pegs into round holes" — cho phép nhét chốt vuông (`SquarePeg`) vào lỗ tròn (`RoundHole`) thông qua một lớp adapter.

Nguồn: [Refactoring.Guru - Adapter in Java](https://refactoring.guru/design-patterns/adapter/java/example) | [Adapter pattern](https://refactoring.guru/design-patterns/adapter)

## Cấu trúc

```
src/refactoring_guru/adapter/example/
├── round/
│   ├── RoundHole.java        # Lỗ tròn - tương thích với RoundPeg
│   └── RoundPeg.java         # Chốt tròn
├── square/
│   └── SquarePeg.java        # Chốt vuông - KHÔNG tương thích với RoundHole
├── adapters/
│   └── SquarePegAdapter.java # Adapter: giả làm RoundPeg, bọc SquarePeg
└── Demo.java                 # Client code (hàm main)
```

## Cách chạy

Từ thư mục `adapter-demo`:

```bash
# Biên dịch toàn bộ vào thư mục out/
javac -d out $(find src -name "*.java")

# Chạy
java -cp out adapter.example.Demo
```

## Kết quả mong đợi

```
Round peg r5 fits round hole r5.
Square peg w2 fits round hole r5.
Square peg w20 does not fit into round hole r5.
```

## Ý tưởng chính

`SquarePegAdapter` kế thừa `RoundPeg` (nên `RoundHole.fits()` chấp nhận nó), nhưng bên trong nó bọc một `SquarePeg`. Khi `getRadius()` được gọi, adapter tính bán kính đường tròn nhỏ nhất bao được chốt vuông, nhờ đó chuyển đổi interface không tương thích thành tương thích.
