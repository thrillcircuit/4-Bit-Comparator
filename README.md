# 4-Bit-Comparator
// 4-bit Comparator(design)
module comparator_4bit(
 input [3:0] A, // 4-bit input A
 input [3:0] B, // 4-bit input B
 output reg A_greater,
 output reg A_equal,
 output reg A_less
);
 always @(*) begin
 if (A > B) begin
 A_greater = 1;
 A_equal = 0;
 A_less = 0;
 end
 else if (A < B) begin
 A_greater = 0;
 A_equal = 0;
 A_less = 1;
 end
 else begin
 A_greater = 0;
 A_equal = 1;
 A_less = 0;
 end
 end
endmodule
