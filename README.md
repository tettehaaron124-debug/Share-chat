import { useState } from "react";
import useUser from "@/utils/useUser";
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import Navbar from "@/components/Navbar";
import {
  Image as ImageIcon,
  Smile,
  Video,
  MoreHorizontal,
  ThumbsUp,
  MessageSquare,
  Share2,
} from "lucide-react";
import useUpload from "@/utils/useUpload";

export default function HomePage() {
  const { data: user } = useUser();
  const queryClient = useQueryClient();
  const [postContent, setPostContent] = useState("");
  const [uploading, setUploading] = useState(false);
  const [upload] = useUpload();

  const { data: postsData, isLoading: postsLoading } = useQuery({
    queryKey: ["posts"],
    queryFn: async () => {
      const res = await fetch("/api/posts");
      if (!res.ok) throw new Error("Failed to fetch posts");
      return res.json();
    },
  });

  const createPostMutation = useMutation({
    mutationFn: async (newPost) => {
      const res = await fetch("/api/posts", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(newPost),
      });
      if (!res.ok) throw new Error("Failed to create post");
      return res.json();
    },
    onSuccess: () => {
      queryClient.invalidateQueries(["posts"]);
      setPostContent("");
    },
  });

  const handlePost = async (e) => {
    e.preventDefault();
    if (!postContent.trim()) return;
    createPostMutation.mutate({ content: postContent });
  };

  return (
    <div className="min-h-screen bg-[#F0F2F5]">
      <Navbar />

      <main className="mx-auto flex max-w-7xl justify-center gap-8 py-4">
        {/* Left Sidebar */}
        <aside className="hidden w-80 lg:block">
          <div className="sticky top-20 space-y-2">
            <a
              href={`/profile/${user?.id}`}
              className="flex items-center gap-3 rounded-lg p-3 hover:bg-gray-200"
            >
              <img
                src={
                  user?.image ||
                  "https://ui-avatars.com/api/?name=" + user?.name
                }
                className="h-9 w-9 rounded-full object-cover"
              />
              <span className="font-medium">{user?.name}</span>
            </a>
            <a
              href="/friends"
              className="flex items-center gap-3 rounded-lg p-3 hover:bg-gray-200"
            >
              <div className="flex h-9 w-9 items-center justify-center rounded-full bg-blue-100 text-[#1877F2]">
                <Video size={24} />
              </div>
              <span className="font-medium">Friends</span>
            </a>
            <a
              href="/messenger"
              className="flex items-center gap-3 rounded-lg p-3 hover:bg-gray-200"
            >
              <div className="flex h-9 w-9 items-center justify-center rounded-full bg-purple-100 text-purple-600">
                <MessageSquare size={24} />
              </div>
              <span className="font-medium">Messenger</span>
            </a>
          </div>
        </aside>

        {/* Feed */}
        <section className="w-full max-w-[680px] space-y-4 px-4">
          {/* Create Post */}
          <div className="rounded-xl bg-white p-4 shadow-sm">
            <div className="flex items-center gap-3 border-b border-gray-200 pb-3">
              <img
                src={
                  user?.image ||
                  "https://ui-avatars.com/api/?name=" + user?.name
                }
                className="h-10 w-10 rounded-full object-cover"
              />
              <button
                onClick={() => document.getElementById("post-input")?.focus()}
                className="flex-1 rounded-full bg-[#F0F2F5] px-4 py-2.5 text-left text-gray-500 hover:bg-gray-200"
              >
                What's on your mind, {user?.name?.split(" ")[0]}?
              </button>
            </div>
            <div className="flex justify-between pt-3">
              <button className="flex flex-1 items-center justify-center gap-2 rounded-lg py-2 hover:bg-gray-100">
                <Video className="text-red-500" />
                <span className="font-medium text-gray-600">Live Video</span>
              </button>
              <button className="flex flex-1 items-center justify-center gap-2 rounded-lg py-2 hover:bg-gray-100">
                <ImageIcon className="text-green-500" />
                <span className="font-medium text-gray-600">Photo/video</span>
              </button>
              <button className="flex flex-1 items-center justify-center gap-2 rounded-lg py-2 hover:bg-gray-100">
                <Smile className="text-yellow-500" />
                <span className="font-medium text-gray-600">
                  Feeling/activity
                </span>
              </button>
            </div>

            {/* Expanded Post Input (Simplified) */}
            <form onSubmit={handlePost} className="mt-4">
              <textarea
                id="post-input"
                value={postContent}
                onChange={(e) => setPostContent(e.target.value)}
                className="w-full resize-none bg-transparent text-lg outline-none"
                placeholder="Write something..."
                rows={2}
              />
              <button
                disabled={!postContent.trim() || createPostMutation.isLoading}
                className="mt-2 w-full rounded-lg bg-[#1877F2] py-2 font-bold text-white transition-colors hover:bg-[#166FE5] disabled:opacity-50"
              >
                Post
              </button>
            </form>
          </div>

          {/* Posts List */}
          {postsLoading ? (
            <div className="flex justify-center p-8">
              <div className="h-8 w-8 animate-spin rounded-full border-b-2 border-[#1877F2]"></div>
            </div>
          ) : (
            postsData?.posts.map((post) => (
              <div key={post.id} className="rounded-xl bg-white shadow-sm">
                <div className="flex items-center justify-between p-4">
                  <div className="flex items-center gap-3">
                    <img
                      src={
                        post.author_image ||
                        "https://ui-avatars.com/api/?name=" + post.author_name
                      }
                      className="h-10 w-10 rounded-full object-cover"
                    />
                    <div>
                      <h4 className="font-bold hover:underline cursor-pointer">
                        {post.author_name}
                      </h4>
                      <p className="text-xs text-gray-500">
                        {new Date(post.created_at).toLocaleString()}
                      </p>
                    </div>
                  </div>
                  <button className="rounded-full p-2 hover:bg-gray-100">
                    <MoreHorizontal size={20} className="text-gray-500" />
                  </button>
                </div>

                <div className="px-4 pb-3">
                  <p className="text-gray-800 whitespace-pre-wrap">
                    {post.content}
                  </p>
                </div>

                {post.image_url && (
                  <img
                    src={post.image_url}
                    className="w-full border-y border-gray-100"
                  />
                )}

                <div className="flex items-center justify-between border-t border-gray-100 px-4 py-1">
                  <button className="flex flex-1 items-center justify-center gap-2 rounded-lg py-2 text-gray-600 hover:bg-gray-100">
                    <ThumbsUp size={18} />
                    <span className="font-medium">Like</span>
                  </button>
                  <button className="flex flex-1 items-center justify-center gap-2 rounded-lg py-2 text-gray-600 hover:bg-gray-100">
                    <MessageSquare size={18} />
                    <span className="font-medium">Comment</span>
                  </button>
                  <button className="flex flex-1 items-center justify-center gap-2 rounded-lg py-2 text-gray-600 hover:bg-gray-100">
                    <Share2 size={18} />
                    <span className="font-medium">Share</span>
                  </button>
                </div>
              </div>
            ))
          )}
        </section>

        {/* Right Sidebar (Contacts) */}
        <aside className="hidden w-80 xl:block">
          <div className="sticky top-20">
            <h3 className="mb-4 text-lg font-bold text-gray-500">Contacts</h3>
            <div className="space-y-2">
              {/* This would be populated with friends */}
              <p className="text-sm text-gray-500">No active contacts</p>
            </div>
          </div>
        </aside>
      </main>

      <style jsx global>{`
        @keyframes spin {
          from { transform: rotate(0deg); }
          to { transform: rotate(360deg); }
        }
      `}</style>
    </div>
  );
}
