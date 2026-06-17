# Libchat
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Libchat</title>
    <style>
        /* ---------- RESET & BASE ---------- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --red: #E53935;
            --red-dark: #C62828;
            --red-light: #FFCDD2;
            --blue: #1A73E8;
            --blue-dark: #0D47A1;
            --blue-light: #BBDEFB;
            --white: #FFFFFF;
            --bg: #F0F2F5;
            --text: #1A1A2E;
            --text-light: #5F6368;
            --shadow: 0 2px 12px rgba(0, 0, 0, 0.10);
            --radius: 12px;
            --transition: 0.25s ease;
        }

        body {
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            background: var(--bg);
            color: var(--text);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        a {
            text-decoration: none;
            color: var(--blue);
        }

        button {
            cursor: pointer;
            border: none;
            background: none;
            font-family: inherit;
            font-size: inherit;
        }

        input,
        textarea {
            font-family: inherit;
            font-size: inherit;
            outline: none;
            border: none;
        }

        /* ---------- SCROLLBAR ---------- */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: var(--bg);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--blue);
            border-radius: 10px;
        }

        /* ---------- HEADER ---------- */
        .header {
            background: var(--white);
            border-bottom: 3px solid var(--red);
            padding: 0 24px;
            height: 68px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
        }

        .header .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 26px;
            font-weight: 800;
            letter-spacing: -0.5px;
        }

        .header .logo span {
            color: var(--red);
        }

        .header .logo .blue {
            color: var(--blue);
        }

        .header .logo .white-dot {
            color: var(--white);
            background: var(--blue);
            border-radius: 50%;
            width: 12px;
            height: 12px;
            display: inline-block;
            margin: 0 2px;
        }

        .header-actions {
            display: flex;
            align-items: center;
            gap: 18px;
        }

        .header-actions .user-badge {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 600;
        }

        .header-actions .user-badge .avatar {
            width: 38px;
            height: 38px;
            border-radius: 50%;
            background: var(--blue);
            color: var(--white);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 16px;
            text-transform: uppercase;
        }

        .btn {
            padding: 9px 22px;
            border-radius: 30px;
            font-weight: 600;
            transition: var(--transition);
            font-size: 14px;
        }

        .btn-primary {
            background: var(--blue);
            color: var(--white);
        }
        .btn-primary:hover {
            background: var(--blue-dark);
            transform: scale(1.02);
        }

        .btn-red {
            background: var(--red);
            color: var(--white);
        }
        .btn-red:hover {
            background: var(--red-dark);
            transform: scale(1.02);
        }

        .btn-outline {
            background: transparent;
            color: var(--blue);
            border: 2px solid var(--blue);
        }
        .btn-outline:hover {
            background: var(--blue);
            color: var(--white);
        }

        .btn-danger-outline {
            background: transparent;
            color: var(--red);
            border: 2px solid var(--red);
        }
        .btn-danger-outline:hover {
            background: var(--red);
            color: var(--white);
        }

        .btn-sm {
            padding: 5px 14px;
            font-size: 12px;
        }

        /* ---------- AUTH CONTAINER ---------- */
        .auth-container {
            flex: 1;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 40px 20px;
            background: linear-gradient(145deg, var(--white) 0%, var(--bg) 100%);
        }

        .auth-card {
            background: var(--white);
            padding: 48px 40px 40px;
            border-radius: 20px;
            box-shadow: var(--shadow);
            width: 100%;
            max-width: 420px;
            border-top: 6px solid var(--red);
        }

        .auth-card h2 {
            font-size: 30px;
            margin-bottom: 6px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .auth-card h2 span {
            color: var(--red);
        }
        .auth-card h2 .blue {
            color: var(--blue);
        }

        .auth-card .subtitle {
            color: var(--text-light);
            margin-bottom: 28px;
            font-size: 15px;
        }

        .auth-card .form-group {
            margin-bottom: 18px;
        }

        .auth-card .form-group label {
            display: block;
            font-weight: 600;
            font-size: 13px;
            margin-bottom: 5px;
            color: var(--text-light);
        }

        .auth-card .form-group input {
            width: 100%;
            padding: 12px 16px;
            border-radius: 10px;
            border: 2px solid #E8ECF0;
            transition: var(--transition);
            background: #FAFBFC;
            font-size: 15px;
        }

        .auth-card .form-group input:focus {
            border-color: var(--blue);
            background: var(--white);
            box-shadow: 0 0 0 4px rgba(26, 115, 232, 0.10);
        }

        .auth-card .auth-toggle {
            margin-top: 20px;
            text-align: center;
            font-size: 14px;
            color: var(--text-light);
        }

        .auth-card .auth-toggle a {
            color: var(--blue);
            font-weight: 600;
            cursor: pointer;
        }
        .auth-card .auth-toggle a:hover {
            text-decoration: underline;
        }

        .auth-card .btn-block {
            width: 100%;
            padding: 13px;
            font-size: 16px;
            margin-top: 6px;
        }

        .auth-error {
            background: var(--red-light);
            color: var(--red-dark);
            padding: 10px 14px;
            border-radius: 8px;
            font-size: 14px;
            margin-bottom: 16px;
            display: none;
        }

        .auth-error.show {
            display: block;
        }

        /* ---------- MAIN FEED ---------- */
        .app-container {
            display: none;
            flex: 1;
            max-width: 780px;
            margin: 0 auto;
            padding: 24px 16px 60px;
            width: 100%;
        }

        .app-container.active {
            display: block;
        }

        /* Create Post */
        .create-post {
            background: var(--white);
            border-radius: var(--radius);
            padding: 20px 24px 24px;
            box-shadow: var(--shadow);
            margin-bottom: 28px;
            border: 1px solid rgba(0, 0, 0, 0.04);
        }

        .create-post .post-input-area {
            display: flex;
            gap: 14px;
            align-items: flex-start;
        }

        .create-post .post-input-area .avatar-sm {
            width: 44px;
            height: 44px;
            border-radius: 50%;
            background: var(--blue);
            color: var(--white);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 17px;
            flex-shrink: 0;
            text-transform: uppercase;
        }

        .create-post textarea {
            flex: 1;
            resize: vertical;
            min-height: 56px;
            max-height: 200px;
            padding: 12px 16px;
            border-radius: 10px;
            border: 2px solid #E8ECF0;
            background: #FAFBFC;
            transition: var(--transition);
            font-size: 15px;
            line-height: 1.5;
        }

        .create-post textarea:focus {
            border-color: var(--blue);
            background: var(--white);
            box-shadow: 0 0 0 4px rgba(26, 115, 232, 0.08);
        }

        .create-post .post-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            margin-top: 14px;
            align-items: center;
            justify-content: space-between;
        }

        .create-post .post-actions .media-buttons {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .create-post .post-actions .media-btn {
            display: flex;
            align-items: center;
            gap: 6px;
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 13px;
            font-weight: 500;
            transition: var(--transition);
            background: var(--bg);
            color: var(--text-light);
        }

        .create-post .post-actions .media-btn:hover {
            background: var(--blue-light);
            color: var(--blue);
        }

        .create-post .post-actions .media-btn.red-hover:hover {
            background: var(--red-light);
            color: var(--red);
        }

        .create-post .post-actions .media-btn input[type="file"] {
            display: none;
        }

        .create-post .post-actions .btn-submit {
            padding: 9px 28px;
            border-radius: 30px;
            background: var(--blue);
            color: var(--white);
            font-weight: 700;
            font-size: 14px;
            transition: var(--transition);
        }

        .create-post .post-actions .btn-submit:hover {
            background: var(--blue-dark);
            transform: scale(1.02);
        }

        .create-post .post-actions .btn-submit:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none;
        }

        .create-post .preview-container {
            margin-top: 14px;
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            align-items: center;
        }

        .create-post .preview-container .preview-item {
            position: relative;
            border-radius: 10px;
            overflow: hidden;
            max-width: 180px;
            max-height: 140px;
            border: 2px solid #E8ECF0;
        }

        .create-post .preview-container .preview-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .create-post .preview-container .preview-item .remove-preview {
            position: absolute;
            top: 4px;
            right: 4px;
            background: rgba(0, 0, 0, 0.7);
            color: #fff;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 14px;
            font-weight: 700;
            transition: var(--transition);
        }

        .create-post .preview-container .preview-item .remove-preview:hover {
            background: var(--red);
        }

        .create-post .video-url-input {
            display: none;
            margin-top: 10px;
            gap: 10px;
            align-items: center;
            flex-wrap: wrap;
        }

        .create-post .video-url-input.show {
            display: flex;
        }

        .create-post .video-url-input input {
            flex: 1;
            min-width: 200px;
            padding: 10px 14px;
            border-radius: 10px;
            border: 2px solid #E8ECF0;
            background: #FAFBFC;
            font-size: 14px;
            transition: var(--transition);
        }

        .create-post .video-url-input input:focus {
            border-color: var(--blue);
            background: var(--white);
            box-shadow: 0 0 0 4px rgba(26, 115, 232, 0.08);
        }

        .create-post .video-url-input .btn-remove-video {
            color: var(--red);
            font-weight: 600;
            padding: 6px 12px;
            border-radius: 8px;
            background: var(--red-light);
            font-size: 13px;
        }

        /* ---------- POSTS ---------- */
        .post {
            background: var(--white);
            border-radius: var(--radius);
            padding: 20px 24px 18px;
            box-shadow: var(--shadow);
            margin-bottom: 20px;
            border: 1px solid rgba(0, 0, 0, 0.04);
            transition: var(--transition);
        }

        .post:hover {
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
        }

        .post .post-header {
            display: flex;
            align-items: center;
            gap: 12px;
            margin-bottom: 12px;
        }

        .post .post-header .avatar {
            width: 44px;
            height: 44px;
            border-radius: 50%;
            background: var(--blue);
            color: var(--white);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 17px;
            flex-shrink: 0;
            text-transform: uppercase;
        }

        .post .post-header .post-user {
            font-weight: 700;
            font-size: 16px;
        }

        .post .post-header .post-user span {
            font-weight: 400;
            color: var(--text-light);
            font-size: 13px;
            margin-left: 8px;
        }

        .post .post-content {
            font-size: 15.5px;
            line-height: 1.6;
            margin-bottom: 14px;
            word-wrap: break-word;
        }

        .post .post-media {
            margin-bottom: 14px;
            border-radius: 10px;
            overflow: hidden;
            background: #F8F9FA;
        }

        .post .post-media img {
            width: 100%;
            max-height: 480px;
            object-fit: cover;
            display: block;
        }

        .post .post-media .video-wrapper {
            position: relative;
            padding-bottom: 56.25%;
            height: 0;
            overflow: hidden;
        }

        .post .post-media .video-wrapper iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: none;
        }

        .post .post-stats {
            display: flex;
            gap: 20px;
            font-size: 13px;
            color: var(--text-light);
            padding: 6px 0 10px;
            border-bottom: 1px solid #EDEFF2;
            margin-bottom: 10px;
        }

        .post .post-stats span {
            display: flex;
            align-items: center;
            gap: 4px;
        }

        .post .post-actions-row {
            display: flex;
            gap: 4px;
            flex-wrap: wrap;
            margin-bottom: 12px;
        }

        .post .post-actions-row .action-btn {
            display: flex;
            align-items: center;
            gap: 6px;
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 14px;
            font-weight: 500;
            transition: var(--transition);
            color: var(--text-light);
            background: transparent;
        }

        .post .post-actions-row .action-btn:hover {
            background: var(--bg);
        }

        .post .post-actions-row .action-btn.liked {
            color: var(--blue);
            background: var(--blue-light);
        }

        .post .post-actions-row .action-btn.loved {
            color: var(--red);
            background: var(--red-light);
        }

        .post .post-actions-row .action-btn .emoji {
            font-size: 18px;
        }

        .post .post-actions-row .action-btn .count {
            font-size: 13px;
        }

        .post .post-actions-row .action-btn.share-btn:hover {
            background: var(--blue-light);
            color: var(--blue);
        }

        /* Reactions popup */
        .reaction-popup {
            display: none;
            position: absolute;
            background: var(--white);
            border-radius: 30px;
            box-shadow: 0 4px 24px rgba(0, 0, 0, 0.18);
            padding: 6px 12px;
            gap: 4px;
            z-index: 10;
            transform: translateY(-10px);
        }

        .reaction-popup.show {
            display: flex;
        }

        .reaction-popup .reaction-option {
            font-size: 28px;
            padding: 4px 6px;
            border-radius: 50%;
            transition: var(--transition);
            cursor: pointer;
            background: transparent;
            line-height: 1;
        }

        .reaction-popup .reaction-option:hover {
            transform: scale(1.4);
            background: var(--bg);
        }

        /* Comments */
        .post .comment-section {
            margin-top: 12px;
            border-top: 1px solid #EDEFF2;
            padding-top: 14px;
        }

        .post .comment-section .comment-input-wrap {
            display: flex;
            gap: 10px;
            align-items: center;
            margin-bottom: 12px;
        }

        .post .comment-section .comment-input-wrap input {
            flex: 1;
            padding: 10px 14px;
            border-radius: 30px;
            border: 2px solid #E8ECF0;
            background: #FAFBFC;
            font-size: 14px;
            transition: var(--transition);
        }

        .post .comment-section .comment-input-wrap input:focus {
            border-color: var(--blue);
            background: var(--white);
            box-shadow: 0 0 0 4px rgba(26, 115, 232, 0.06);
        }

        .post .comment-section .comment-input-wrap .btn-comment {
            padding: 8px 18px;
            border-radius: 30px;
            background: var(--blue);
            color: var(--white);
            font-weight: 600;
            font-size: 13px;
            transition: var(--transition);
            white-space: nowrap;
        }

        .post .
