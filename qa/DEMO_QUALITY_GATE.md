# Argus Demo Quality Gate

- Schema: `argus_demo_quality_gate_v1_3_kfir_semantic_color_iconography_mobile_qa`
- Generated: `2026-05-14T19:14:10Z`
- Demo: `/home/or/argus/runs/wgs/2026-05-14-us-plumbers-wgs50/E5/easy-flow-plumbing-milwaukee-wisconsin/site/index.html`
- Design brief: `/home/or/argus/runs/wgs/2026-05-14-us-plumbers-wgs50/E5/easy-flow-plumbing-milwaukee-wisconsin/DESIGN_BRIEF.json`
- Verdict: **PASS**
- Score: **9.5/10** (min `8.0`)

## Blockers
- none

## Warnings
- generic_template_smell: business name, template

## Scores
- `design_brief_completeness`: 1.5/1.5
  - present_fields=50/50
  - brief_present
- `business_specificity`: 1.2/1.5
  - business_name_present
  - city_or_service_area_present
  - category_or_service_language_present
  - public_fact_boundary_present
  - demo_boundary_present
  - generic_smell_penalty
- `sca_information_architecture`: 2.0/2.0
  - h1_present
  - h2_count=4
  - section_count=15
  - service_intent_language
  - trust_stack_language
  - faq_or_question_block
  - contact_action_path
  - meta_description_present
  - title_present
- `cta_architecture`: 1.8/2.0
  - cta_candidates=6
  - safe_action_links=6
  - primary_cta_text_present
  - cta_appears_early_in_document
  - sticky_or_fixed_mobile_cta_cue
  - rendered_mobile_first_viewport_actions=2
- `visual_craft`: 2.0/2.0
  - color_tokens=90
  - gradient_or_depth_treatment
  - subtle_motion_or_microinteraction_cue
  - reduced_motion_support_cue
  - shadow_depth
  - intentional_shape_radius
  - font_family_declared
  - grid_or_flex_layout
  - typographic_tuning
  - section_rhythm
  - component_motifs_cards_badges
  - professional_iconography_cue_svg_count=19
  - semantic_color_roles_documented
- `mobile_conversion_basics`: 1.0/1.0
  - viewport_meta
  - lang=en dir=ltr
  - responsive_media_query
  - tap_target_or_button_padding_cue
  - rendered_mobile_first_viewport_cta
  - screenshots_captured

## Evidence snapshot
- title: `Easy Flow Plumbing | Plumbing in Milwaukee, Wisconsin — Demo concept`
- noindex_present: `True`
- viewport_meta_present: `True`
- lang: `en`
- dir: `ltr`
- h1_count: `1`
- h2_count: `4`
- section_count: `15`
- cta_candidates_count: `6`
- safe_action_links_count: `6`
- css_color_tokens_count: `90`
- svg_icon_count: `19`
- rendered_mobile_first_viewport_customer_actions: `2`
- rendered_mobile_narrow_first_viewport_customer_actions: `1`
- rendered_overflow_failures: `0`
- rendered_sticky_overlap_failures: `0`
- screenshots:
  - `/home/or/argus/runs/wgs/2026-05-14-us-plumbers-wgs50/E5/easy-flow-plumbing-milwaukee-wisconsin/site/qa/screenshots/mobile_narrow_320-quality-gate.png`
  - `/home/or/argus/runs/wgs/2026-05-14-us-plumbers-wgs50/E5/easy-flow-plumbing-milwaukee-wisconsin/site/qa/screenshots/mobile_340-quality-gate.png`
  - `/home/or/argus/runs/wgs/2026-05-14-us-plumbers-wgs50/E5/easy-flow-plumbing-milwaukee-wisconsin/site/qa/screenshots/mobile_360-quality-gate.png`
  - `/home/or/argus/runs/wgs/2026-05-14-us-plumbers-wgs50/E5/easy-flow-plumbing-milwaukee-wisconsin/site/qa/screenshots/mobile_375-quality-gate.png`
  - `/home/or/argus/runs/wgs/2026-05-14-us-plumbers-wgs50/E5/easy-flow-plumbing-milwaukee-wisconsin/site/qa/screenshots/mobile_390-quality-gate.png`
  - `/home/or/argus/runs/wgs/2026-05-14-us-plumbers-wgs50/E5/easy-flow-plumbing-milwaukee-wisconsin/site/qa/screenshots/mobile_412-quality-gate.png`
  - `/home/or/argus/runs/wgs/2026-05-14-us-plumbers-wgs50/E5/easy-flow-plumbing-milwaukee-wisconsin/site/qa/screenshots/mobile_430-quality-gate.png`
  - `/home/or/argus/runs/wgs/2026-05-14-us-plumbers-wgs50/E5/easy-flow-plumbing-milwaukee-wisconsin/site/qa/screenshots/desktop-quality-gate.png`

## Interpretation
This gate is a deterministic pre-send filter. Passing it does not replace human taste review, but failing it blocks WGS/SRS publish/send readiness until fixed.
