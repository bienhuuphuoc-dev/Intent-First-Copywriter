# Intent-First Copywriter

> **Status: Public beta** — structurally validated and ready for real-user
> testing. Voice-matching quality has not yet been established by independent
> blind evaluation.
>
> **Trạng thái: Public beta** — đã vượt kiểm tra cấu trúc và sẵn sàng cho người
> dùng thật thử nghiệm. Chất lượng học giọng chưa được chứng minh bằng đánh giá
> mù độc lập.

> Write with AI without losing the author's intent or voice.
>
> Viết cùng AI nhưng không đánh mất ý định và giọng riêng của người viết.

Intent-First Copywriter is a portable Agent Skill for writing, rewriting, and
auditing content. It learns from the author's samples and approved revisions,
protects factual and commitment boundaries, and removes generic AI-sounding
patterns without imposing a bundled brand voice.

Intent-First Copywriter là Agent Skill giúp viết mới, viết lại và kiểm tra nội
dung. Skill học từ mẫu viết và các bản chỉnh sửa được tác giả duyệt, bảo vệ sự
trung thành với ý định và giới hạn cam kết, đồng thời loại bỏ lối viết AI chung
chung mà không áp đặt một giọng thương hiệu cố định.

**GitHub description:** A copywriting skill that preserves intent, learns the
author's voice from revisions, and removes generic AI language without imposing
a fixed style. / Skill viết nội dung giữ đúng ý định, học giọng từ các bản chỉnh
sửa và loại bỏ ngôn ngữ AI chung chung mà không áp đặt phong cách cố định.

## What it does / Skill làm gì

- Preserves the speaker, purpose, facts, uncertainty, and intended action.
- Learns voice traits from evidence instead of inventing personality.
- Detects formulaic AI language, marketing inflation, and fake-human quirks.
- Keeps author profiles separate from the reusable skill.
- Records durable preferences without learning typos as style.

---

- Giữ đúng chủ thể, mục đích, dữ kiện, mức độ chắc chắn và hành động mong muốn.
- Học giọng từ bằng chứng thay vì tự bịa cá tính cho người viết.
- Phát hiện ngôn ngữ AI công thức, marketing phóng đại và sự “tự nhiên” giả tạo.
- Tách dữ liệu giọng của từng tác giả khỏi skill dùng chung.
- Ghi nhận sở thích lâu dài nhưng không học lỗi chính tả thành phong cách.

## Install / Cài đặt

Copy `skills/intent-first-copywriter` into the skills directory supported by
your agent runtime.

Sao chép thư mục `skills/intent-first-copywriter` vào thư mục skills mà agent
runtime của bạn hỗ trợ.

Example for a project-scoped Codex setup:

```bash
mkdir -p .agents/skills
cp -R skills/intent-first-copywriter .agents/skills/
```

## Five-minute trial / Thử trong 5 phút

1. Install the skill in your agent runtime.
2. Choose one draft you have personally edited before.
3. Provide two or three representative writing samples.
4. Ask the skill to preserve every fact, limit, and commitment.
5. Compare its output with your current prompt without revealing which is
   which. Record the minutes needed to reach a publishable version.

---

1. Cài skill vào agent runtime của bạn.
2. Chọn một bản nháp mà chính bạn từng chỉnh sửa.
3. Cung cấp hai hoặc ba bài viết đại diện cho giọng của bạn.
4. Yêu cầu skill giữ nguyên mọi dữ kiện, giới hạn và mức độ cam kết.
5. So sánh mù với prompt bạn đang dùng, rồi ghi lại số phút cần để đưa mỗi bản
   đến trạng thái có thể xuất bản.

Suggested prompt:

```text
Use $intent-first-copywriter to rewrite the draft below. Preserve every fact,
uncertainty, limit, and commitment. Infer voice only from my samples. Return the
publication-ready draft, then list any claim you could not verify.

Voice samples:
[paste 2–3 representative samples]

Draft:
[paste the draft]
```

## Use / Sử dụng

```text
Use $intent-first-copywriter to rewrite this draft in my voice while preserving
all factual limits and commitments. Here are three representative samples: ...
```

```text
Dùng $intent-first-copywriter viết lại bản nháp này theo giọng của tôi nhưng
không thay đổi dữ kiện hoặc mức độ cam kết. Đây là ba bài viết mẫu: ...
```

If no reliable samples are supplied, the skill writes in a clear, restrained,
neutral voice and does not pretend it has matched the author.

Nếu chưa có mẫu đáng tin cậy, skill sẽ dùng giọng rõ ràng, tiết chế và trung
tính; skill không giả vờ rằng đã học được giọng của tác giả.

## Important boundary / Ranh giới quan trọng

This project improves editorial quality. It does not guarantee AI-detector
results and must not be used to misrepresent authorship.

Project này giúp cải thiện chất lượng biên tập. Nó không bảo đảm kết quả từ AI
detector và không nên được dùng để trình bày sai về nguồn gốc tác giả.

## Evidence / Bằng chứng hiện có

The beta currently establishes structural validity, explicit editorial rules,
and repeatable test cases. It does **not** establish that the skill outperforms a
strong custom prompt or transfers reliably across authors, languages, and
channels. See [VALIDATION.md](VALIDATION.md).

Phiên bản beta hiện mới xác nhận cấu trúc hợp lệ, quy tắc biên tập rõ ràng và
các test case có thể chạy lại. Nó **chưa** chứng minh skill tốt hơn một custom
prompt được viết kỹ hoặc học giọng ổn định giữa nhiều tác giả, ngôn ngữ và kênh
nội dung. Xem [VALIDATION.md](VALIDATION.md).

## Examples and feedback / Ví dụ và phản hồi

- Review the illustrative [before/after examples](examples/README.md).
- Run the same blind comparison on your own text.
- Submit structured results with the **Beta voice test** issue template.

---

- Xem các [ví dụ before/after minh họa](examples/README.md).
- Chạy so sánh mù tương tự trên chính bài viết của bạn.
- Gửi kết quả bằng issue template **Beta voice test**.

## Structure

```text
skills/intent-first-copywriter/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── anti-patterns.md
    ├── editorial-rubric.md
    ├── learning-protocol.md
    ├── test-cases.md
    └── voice-calibration.md
```

## License

MIT
