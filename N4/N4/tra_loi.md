\## Bề rộng thẻ ở 390, 768, 1024, 1280 px



| Viewport | Bề rộng vùng nội dung `main` | Số cột / gap `1rem = 16px` | Công thức | Bề rộng mỗi `.tour-card` |

| --- | --- | --- | --- | --- |

| 390 px | `390 - 32 = 358 px` | 1 cột, 0 gap | `358 px` | 358px |

| 768 px | `768 - 32 = 736 px` | 2 cột, 1 gap | `(736 - 16) / 2` | 360px |

| 1024 px | `1024 - 32 = 992 px` | 4 cột, 3 gap | `(992 - 48) / 4` | 236px |

| 1280 px | `1280 - 32 = 1248 px` | 4 cột, 3 gap | `(1248 - 48) / 4` | 300px |



\## Đặt thử `flex-basis: 50%` ở khối 768 px



\- \*\*Kết quả:\*\* Mỗi dòng chỉ có \*\*1 thẻ\*\*.



\- \*\*Vì sao:\*\* Ở khung nhìn `768 px`, vùng nội dung của `.tour-list` rộng `736 px`. Khi đặt `flex-basis: 50%`, mỗi thẻ có kích thước cơ sở là `368 px`. Hai thẻ cộng thêm khoảng cách `gap: 1rem` ở giữa sẽ chiếm `368 + 368 + 16 = 752 px`, vượt quá `736 px`. Do `.tour-list` có `flex-wrap: wrap`, thẻ thứ hai không đủ chỗ nằm cùng dòng nên bị đẩy xuống dòng mới.

