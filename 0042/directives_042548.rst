.. file-id: 42548
.. generated: 2025-11-06T03:45:08.747212Z

Directive Stress Suite
======================

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_9.png
    :alt: example
    :align: center
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python
print('no indent under code-block')
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 120px
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_23.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.

.. separator: 5

.. code-block:: json

    { "k": "v" }

.. separator: 6

.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 120px
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 75%
.. figure:: /images/fig_55.png
    :align: left
    :width: 480px

    Test only.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_7.png
    :alt: icon
    :align: left
    :width: 75%
.. code-block:: text

    console.log("hello")
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 4

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_55.png
    :align: right
    :width: 120px

    Performance case.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
