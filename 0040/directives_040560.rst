.. file-id: 40560
.. generated: 2025-11-06T03:45:08.397767Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 6

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_77.png
    :align: left
    :width: 50%

    Demo figure.
.. code-block:: yaml

    key: value
.. code-block:: json

    { "k": "v" }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_72.png
    :align: right
    :width: 240px

    Demo figure.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: yaml

    key: value
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2

.. separator: 1

.. figure:: /images/fig_60.png
    :align: right
    :width: 240px

    Demo figure.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_32.png
    :align: right
    :width: 50%

    Test only.
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 50%

.. separator: 1

.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_80.png
    :align: center
    :width: 50%

    Performance case.
.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 120px
.. figure:: /images/fig_48.png
    :align: left
    :width: 50%

    Caption with *emphasis*.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. image:: /images/example_9.png
    :alt: example
    :align: left
    :width: 50%
