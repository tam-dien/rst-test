.. file-id: 58840
.. generated: 2025-11-06T03:45:11.919479Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_56.png
    :align: right
    :width: 120px

    Test only.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_1.png
    :alt: diagram
    :align: center
    :width: 120px

.. separator: 7

.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_81.png
    :align: left
    :width: 480px

    Sample caption.
.. code-block:: python

    print('hello')
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_77.png
    :align: right
    :width: 480px

    Test only.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.

.. separator: 8

.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 480px
.. code-block:: rust

    fn main() { println!("hello"); }
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 50%
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.

.. separator: 2

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. figure:: /images/fig_73.png
    :align: left
    :width: 240px

    Performance case.
.. figure:: /images/fig_70.png
    :align: right
    :width: 480px

    Demo figure.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. figure:: /images/fig_59.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_6.png
    :alt: icon
    :align: left
    :width: 75%
.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 480px
.. image:: /images/example_9.png
    :alt: example
    :align: center
    :width: 50%
